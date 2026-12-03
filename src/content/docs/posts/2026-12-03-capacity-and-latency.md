---
title: How to estimate capacity for a latency target
description: "Turn daily traffic into a peak request rate, size the resources behind each request, and test whether callers get a response on time."
tags: [system-design, estimation, latency, capacity-planning]
date: 2026-12-03
canonical: https://waggertron.github.io/tech-learning/posts/2026-12-03-capacity-and-latency/
---

A clinic directory handles ten million patient lookups a day. When someone searches by phone number, the result should arrive within 100 milliseconds. How many servers does that take?

Two clinics could make the same number of lookups and need different answers. One spreads traffic across the day. The other opens appointments at 9 a.m. and receives half its searches in the first hour. Start with when requests arrive, then follow one request through the system. You can use the same calculations for a product search, a message read, or a booking.

## Turn a daily count into a peak rate

If you have request logs, count requests for each operation in short intervals during busy periods. A minute with 60,000 lookups averages 1,000 lookups per second and can still contain a shorter burst. If you have only a user forecast, multiply active users by operations per user in the same period. Estimate reads and writes separately because they do different work.

Suppose the directory serves all ten million lookups during 16 hours. The requirement is to handle five times the **average during those hours**.

| Calculation | Directory example |
| --- | --- |
| Active seconds per day | 16 × 3,600 = 57,600 seconds |
| Average arrival rate | 10,000,000 ÷ 57,600 ≈ 174 lookups/s |
| Required peak rate | 5 × (10,000,000 ÷ 57,600) ≈ 868 lookups/s |
| Chosen test rate | Round up to 1,000 lookups/s |

The fivefold multiplier is an assumption you can replace. Halving the active window to eight hours doubles the required peak to about 1,736/s. If you are guessing at either input, calculate both cases before choosing what to test.

Give the latency requirement a measurement boundary. For this example, during a 30-minute run at 1,000 lookups/s, at least 99.9% of attempts from the intended client region must return a correct result. Of successful attempts, at least 99% must finish within 100 ms, timed from starting the request to receiving the full response. That last limit is the **99th percentile**, or p99. Counting failures separately keeps fast errors from making an overloaded service look healthy.

## Follow one request to size each resource

A phone lookup reads a directory entry to find a patient ID, then reads the patient record. At 1,000 successful single-match lookups/s, each store receives 1,000 reads/s. If both share a database, it must serve 2,000 reads/s with that mix of item sizes. For your service, multiply each operation's peak rate by its calls to each dependency, then add contributions that occur at the same time. Include retries and misses at their expected frequencies.

| Quantity | How to calculate it | Example using decimal units |
| --- | --- | --- |
| Outgoing payload | Responses/s × average bytes/response | 1,000 × 10,000 bytes = 10 MB/s, or 80 megabits/s before protocol overhead |
| Stored payload | Distinct retained records × average bytes/record | 1 million patients × 10 KB = 10 GB before indexes, directory entries, and backups |
| Retained event history | New events/day × bytes/event × retention in days | If each lookup adds a 200-byte event kept for 30 days, 10 million × 200 × 30 = 60 GB before copies |

Reading the same record twice sends its bytes twice while leaving one record on disk. Use measured response sizes for network estimates and stored sizes for disk estimates. If the database meters work by item size, convert the read rate into its capacity units before comparing it with a limit. Test popular keys too. A single busy partition can queue requests while others sit idle.

## Decide where the milliseconds can go

Start with the client's 100 ms and assign time to the work it waits for. One possible allocation gives the network 25 ms, routing and authorization 15 ms, the directory read 10 ms, the patient read 15 ms, application work 5 ms, and queueing 5 ms. That uses 75 ms and leaves 25 ms for variation.

Both reads count because the second needs the ID returned by the first. For independent calls started together, the response waits for the slowest required call. Trace individual requests to see where the time went. Adding each stage's p99 cannot establish the whole request's p99 because different requests can be slow at different stages.

## Calculate concurrency and server count

During a stable interval, **average requests in flight = completed requests/s × mean response time in seconds**. This is Little's Law. If the example sustains 1,000/s and the measured mean is 40 ms, an average of 40 requests are outstanding. Use the mean over the same interval and boundary as the throughput measurement. To size database concurrency, repeat the calculation with database calls/s and their mean duration. A request can spend much of its lifetime waiting outside the database.

Benchmark one application instance with representative data and the expected operation mix. Increase arrivals until the latency or success target fails, or the queue keeps growing. Pick a sustainable rate from the passing runs. Suppose that rate is 300 lookups/s per instance. This is an illustrative benchmark input you would replace with your measurement.

- **Healthy instances needed** = peak rate ÷ sustainable rate per instance, rounded up. For 1,000 ÷ 300, four healthy instances are required.
- To tolerate one unavailable instance, run five so four survive.
- To tolerate losing one of three equal zones, run two instances per zone. That gives six total and four survivors. Those four have an estimated capacity of 1,200/s if traffic redistributes evenly and the shared database keeps up.

If the benchmark yields 200/s instead, you need five healthy instances for the same peak. Changing this one measurement changes the fleet decision even though the daily count and latency target stayed fixed.

## Test the claim from the client

Schedule new requests at the chosen arrival rate independently of earlier responses. A client that waits for every response before sending another can quietly reduce traffic just when the service slows down. Check how many requests actually started. At 1,000/s for 30 minutes, expect 1.8 million attempts.

Use representative record sizes, popular keys, and caller locations. Record latency through the final byte, correct responses, timeouts, and queue depth. Compare the results with both targets. Repeat with a realistic opening burst and during the loss of the capacity you planned to survive. Measure the transition as traffic moves to healthy instances.

If the client sees 130 ms p99, examine traces from slow requests. Time waiting for a database connection points toward pool contention or long queries. Time spent receiving the response across a distant network points toward payload size or placement. Change the part that consumed the time and rerun the same workload so the results are comparable.

## Worksheet for your service

Copy one row set per operation. Beside each input, record where it came from, such as a traffic log, a product requirement, or a forecast. Give uncertain inputs a low and high value and run the arithmetic twice.

| Fill in | Your calculation |
| --- | --- |
| Operation and objective | ___% correct responses, with ___% of successes within ___ ms, measured from ___ to ___ |
| Busy window | ___ users × ___ operations/user ÷ ___ active seconds = ___ operations/s |
| Design load | ___ operations/s × ___ peak multiplier = ___ peak operations/s, or use a measured peak of ___ |
| Shared dependency | Sum of (peak operations/s × calls/operation) across callers = ___ calls/s |
| Network and storage | ___ responses/s × ___ bytes = ___ bytes/s outgoing. ___ retained records × ___ bytes = ___ bytes stored |
| Time budget | ___ ms network + ___ ms sequential work + ___ ms longest parallel branch + ___ ms waiting + ___ ms margin = ___ ms |
| Average concurrency | ___ completions/s × ___ seconds mean duration = ___ in flight |
| Fleet size | Round up (___ peak operations/s ÷ ___ measured operations/s per instance). Place enough instances to leave ___ healthy after the specified failure |
| Pass criteria | Sustain ___ actual arrivals/s for ___ minutes. Record client p99, success rate, and whether queues grow |

## References

- [Google SRE, Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Grafana k6, Open and closed workload models](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)

## Related topics

- [Back-of-envelope estimation](../../topics/system-design/estimation/)
- [Load balancing](../../topics/system-design/load-balancing/)
