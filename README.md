# DeskCloud

**Work in progress** · A homelab built around an old HP EliteBook and a gaming PC.

The laptop can stay on all day. The PC has the GPU. I'd like to run jobs on the GPU when I need it and still be able to turn the PC off without breaking everything else.

## On the laptop today

The EliteBook runs Ubuntu Server. Two things I use it for:

- **[Reels Analyzer](https://github.com/Himanshu-Dedha/reels-analyzer)** serves my archive over MCP. I can search from my phone without having to run a vision model every time I ask a question.
- **JobTrack** keeps track of applications and renders résumés from LaTeX. A systemd timer takes a nightly snapshot using SQLite's online backup API and keeps the latest 14. Those copies live on the same machine, so losing the disk would take them out too.

## Next experiment

Before building a scheduler, I want to see what fits in 8 GB of VRAM. I'll start with a fixed set of inputs and record peak memory, time to first token and tokens per second. Then I want to try the same workload under a lower power limit.

The test I'm most curious about comes after that. What does the laptop tell me if I switch the PC off halfway through a request?

## Things that broke

### Two computers, one name

SSH would hang and ping would time out. My laptop and desktop had names that differed only by capitalization. To mDNS, they were the same name. Sometimes I was trying to connect to the wrong computer.

I gave each machine a distinct name based on its job. Now when a connection looks flaky, my first check is whether the address I got back belongs to the machine I meant to reach.

### It started working when I opened tcpdump

While I was looking into `.local` resolution, I started a packet capture. Suddenly the name resolved.

I had a tempting theory. A capture can put the interface into promiscuous mode, which could change what traffic it receives. But when I stopped the capture, resolution kept working. A stale cache could also explain the timing. I couldn't isolate the cause.

Next time I'll record the resolved address before, during and after the capture, then repeat with `tcpdump -p` to leave promiscuous mode alone.
