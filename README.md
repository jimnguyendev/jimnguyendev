<p align="center">
  <a href="https://doe.oflight.dev/"><picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="header-tall.jpg">
    <source media="(max-width: 600px)" srcset="header-tall.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="header-wide.jpg">
    <img src="header-wide.webp" alt="Jim Nguyen. I make Doe, an API client you share with your coding agent. In a dark forest an agent says: the order and payment flow works. Then a white doe made of light appears, and ten API calls can be read. Four of them failed: 401, 401, 422 and 500." width="860">
  </picture></a>
</p>

Say you ask an agent to test ordering and paying in a shop. It comes back with one line: it works. Behind that line are ten calls, and four of them failed.

I made **[Doe](https://doe.oflight.dev/)** to be able to see them. You use the window and your agent uses the command line, on the same folder of text files, and the calls it makes through Doe show up in your window. It is a native app for macOS, Linux and Windows, with no account.

### Why it is called Doe

I'm a fan of the late Alan Rickman, and of his Severus Snape most of all.

In the last Harry Potter book, a silver doe made of light walks up to Harry in a forest in winter and leads him to the sword he needs. He has no idea who sent it. It was Snape, who had been helping him for years. Harry only finds out when he gets to see Snape's memories.

My coding agent makes more API calls than I do now. When it's done it tells me everything works, and I have to take its word for it. I wanted to be able to go back and look at what it did, the way Harry does with the memories. [The rest of the story](https://doe.oflight.dev/#story)

<a href="https://github.com/jimnguyendev/doe"><img src="https://raw.githubusercontent.com/jimnguyendev/doe/main/docs/pictures/window.jpg" alt="The window of Doe. Claude Code has just created an order, and its request and the 201 response are open." width="860"></a>

### Try it

```sh
brew install jimnguyendev/tap/doe
mkdir api && cd api && doe init
claude mcp add doe -- doe mcp    # let Claude Code work in the same folder
doe open
```

On Windows, or without Homebrew: [other ways to install](https://github.com/jimnguyendev/doe#install)

### Also by me

- **[Cyclops](https://cyclops.oflight.dev/)**, a headless browser for AI agents that also sees the page. Like Doe it is written in [Blood](https://blood-lang.org/), without Chromium. It took the picture at the top. [Source](https://github.com/jimnguyendev/cyclops)
- **[jimmy-kit](https://github.com/jimnguyendev/jimmy-kit)**, skills for Claude Code, Codex and Gemini: product discovery, quality gates, engineering workflows, Go and databases.
