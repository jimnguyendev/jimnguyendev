<p align="center">
  <a href="https://jimnguyendev.github.io/doe/"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="header.jpg">
    <img src="header.webp" alt="Jim Nguyen. I make Doe, an API client you share with your coding agent, and Cyclops, a headless browser for agents. Behind the words, a white doe made of light appears in a dark forest." width="860">
  </picture></a>
</p>

### What I am building

- **[Doe](https://github.com/jimnguyendev/doe)** is a native API client for macOS, Linux and Windows. You use the window and your agent uses the command line, on the same folder of text files. The calls it makes through Doe show up in your window. [Website](https://jimnguyendev.github.io/doe/) · [Releases](https://github.com/jimnguyendev/doe/releases/latest)
- **[Cyclops](https://github.com/jimnguyendev/cyclops)** is a headless browser for AI agents that also sees the page. Written from scratch in [Blood](https://blood-lang.org/), one file, no Chromium. [Website](https://jimnguyendev.github.io/cyclops/) · [Releases](https://github.com/jimnguyendev/cyclops/releases/latest)
- **[jimmy-kit](https://github.com/jimnguyendev/jimmy-kit)** is a skill kit for Claude Code, Codex and Gemini: product discovery, quality gates, engineering workflows, Go and databases.

<a href="https://jimnguyendev.github.io/doe/"><img src="https://raw.githubusercontent.com/jimnguyendev/doe/main/docs/pictures/window.jpg" alt="The window of Doe, with an order that an agent created" width="860"></a>

### Why it is called Doe

In the last Harry Potter book, a silver doe made of light walks up to Harry in a forest in winter and leads him to the sword he needs. He has no idea who sent it. It was Snape, who had been helping him for years, and Harry only finds out when he gets to see Snape's memories.

My coding agent makes more API calls than I do now. When it is done it tells me everything works, and the calls are somewhere up in the terminal. I wanted to be able to go back and look at what it did. [The rest of the story](https://jimnguyendev.github.io/doe/#story)

### Try it

```sh
brew install jimnguyendev/tap/doe
mkdir api && cd api && doe init
doe import "curl https://api.github.com/users/jimnguyendev"
doe open
```

To let Claude Code work in the same folder: `claude mcp add doe -- doe mcp`

### Find me

[Substack](https://substack.com/@jimnguyen) · [X](https://x.com/Jimdev_zzz) · [LinkedIn](https://www.linkedin.com/in/jimdevzz/)
