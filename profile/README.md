<img src="https://raw.githubusercontent.com/whydbg/.github/HEAD/profile/banner.png" alt="whydbg: every bug has a why. Open-source tools for debugging and reverse engineering.">

A debugger can show you every register and every byte, and still leave the hard question to you:
**why did this happen?**

The line that crashes is often not the line with the bug. The real mistake may be a `free()` or
a bad write that ran long before. Finding it usually means setting breakpoints, running again
and reading memory by hand.

We build open-source tools that do that work and show you how they got there.

### What we care about

- **Evidence with every answer.** You see the allocation, the write or the value behind it, so you can check it yourself.
- **Real binaries.** Stripped, optimized or built by someone else. You shouldn't need a rebuild to get an answer.
- **Your setup stays yours.** Our tools plug into what you already use. We start with the debugger; disassemblers and AI agents come next.

### Get involved

If one of our tools gives you a wrong answer, open an issue in its repository with the program or
input that caused it. That is the report we learn the most from.
