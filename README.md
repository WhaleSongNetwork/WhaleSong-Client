<div align="center">

# WhaleSong

**Eliminate corporate tyranny! AI belongs to the people!**

English · [中文](README_CN.md)

</div>

----

## What is WhaleSong

**WhaleSong is an experimental, distributed marketplace for compute.**

Ordinary engineers and AI hobbyists can't get their hands on professional accelerator cards, so running a local LLM is out of reach — and hosted APIs are priced arbitrarily and often absurdly.

We're trying to build a new order outside the traditional trading system, and to lay the groundwork for distributed LLM API service.

<br/>

We connect the GPU in your gaming PC to the network, where it provides compute for AI inference and similar workloads.

Once you've joined, you can take on jobs in the task marketplace that match your hardware, or run LLM API service on your own or as part of a team — and earn DSC tokens in proportion to your contribution.

You can spend DSC at any time on the LLM APIs available across the network.

Your machine exposes an **OpenAI-compatible** `/v1` endpoint, and that's where you consume it.

## Available APIs

At this stage we offer only the latest models from open-weight families such as DeepSeek and Qwen.

Other API providers are welcome to join later.

## Our commitments

- The client runs locally. We use only your GPU; CPU and memory stay low

- Your account is generated on your own machine. The private key is never uploaded, no phone number or email is required, and there is no advertising

- You may stop whenever you like. The credit you've earned does not expire
  (We do recommend spending it reasonably soon, to avoid losses from API price movements)

- A clean client: nothing is left behind, no hidden services. Delete the program folder at any time to remove it completely
  (Note that without a backup, your account may be lost forever)

## FAQ

**How much of my machine does it use?**
Only the GPU. CPU and memory stay low, and everyday work is unaffected. Pause from the Compute page whenever you want to play something. If the animated background costs you performance, turn it off in Settings.

**My antivirus flags it — what should I do?**
The client downloads compute components and keeps the GPU busy; the behaviour resembles mining Trojans and other malicious software, so false positives are a real risk. Add the program folder to your allowlist.
It does not modify system settings, and it does not start with Windows — add a shortcut to your desktop or Startup folder yourself.

----

Please note: during the closed beta, this repository publishes client binaries and documentation only, no source code.

For bug reports, please open an Issue or wait for our Discord.
