Contributions are highly welcome! Be it bug reports, feature requests or PRs. However, please keep a bunch of "rules" in mind when wanting to contribute.

## No pressure, please
Please don't set your expectations too high or put any pressure. Wakapi is for free and built for fun and out of passion. **Please be kind**, respectful and do not _demand_ anything by any means when requesting new features.

## Accept rejects
Be indulgent if your feature request or PR gets rejected. While we're open for suggestions of all kinds, **Wakapi is ultimately maintained by @muety** (me) as the author and core contributor. Even if a feature- or change request may objectively be sensible, I still reserve to have the final say (sorry :v:).

## Ask first, then code
Please do not submit a PR out of the blue. Before submitting a PR and requesting a review, please file an issue first and spark a discussion about your intended change. If you intend to submit a PR for an already existing issue (feature request or bug), please still leave a comment in that issue first to signal your interest for implementing it. It's not uncommon that issue, despite being still open, have become obsolete in the meanwhile and you shouldn't be wasting your time with something that's potentially not of need anymore.

## Minimalism
In accordance with our [design goals](https://github.com/muety/wakapi/wiki/Design-Goals), try to keep things as minimalist as possible ([KISS](https://en.wikipedia.org/wiki/KISS_principle)). Don't over-engineer things. Use the standard library as extensively as possible and only pull in new dependencies if they are really needed.

## AI contributions
Please do not submit purely AI-generated code. My views might be somewhat old-fashioned in this regard, but I think [coding is for fun](https://muetsch.io/statement-about-generative-ai.html) and so is the whole of this project. While AI comes with great opportunities, it also poses some major challenges for open-source projects and the maintainers and breaks the [open-source social contract](https://go.dev/blog/llm-era#the-open-source-social-contract) to an extent. 

I pretty much completely agree with the views of the Go team itself about AI contributions – written down in their excellent article on [Go Contributions in the LLM Era](https://go.dev/blog/llm-era) – and want to establish similar expectations for Wakapi.

> If an author hasn’t taken the time to review and stand behind their own contribution, it is unacceptable and unprofessional to expect a maintainer to spend their scarce time on it. [...] Today we have human reviewers and we expect human contributors on the other side. It remains the contributor’s responsibility as an author to convince the reviewer that they understand what their code is doing and are honest about their limits of understanding.

Specifically, I expect (largely borrowed from Go's guidelines):
- A contributor has **self-reviewed any contribution** (code, commit messages, documentation, and bug reports) before requesting a code review or sending it to the project.
- They **can explain _every line of code changed_** or discuss an issue commented on in detail.
- AI assistance **must be disclosed** on the issue and / or PR.
- Bug reports and fixes must **clearly state why they are important**. What’s the impact radius of the bug? Is it affecting real people and projects, or is the impact hypothetical? Also, keep in mind that **not every issue on the issue tracker deserves to be fixed**.
- Issues and PRs must feature a concise summary at the top, **written by hand**.

If a contribution does not meet these expectations, maintainers may close it without review.

I don't expect contributions to be fully hand-written. AI assistance is fine. But letting some LLM run over the code base and then blindly submitting its output is not the point of open source in my opinion. I'd rather want contributors to spend time familiarizing themselves with the code base, try to wrap their heads around how things work under the hood and then start coding. Please respect this :pray: 

## Architecture
Even though this is probably a less common pattern in the Go community, Wakapi's internal architecture roughly follows an **MVC approach**, involving _model definitions_, _repositories_, _services_ and _views_. Repositories and services are the implementations of respective interfaces (which come in especially handy for [mocking](https://github.com/muety/wakapi/tree/master/mocks)). We found this approach to work very well in the past, so please make yourself a little familiar with the existing code base in that regard.

## Code style
We don't have strict coding guidelines, however, there are a few dos and don'ts. 
  1. Try to **avoid nil pointers** for the sake of nullability. Let's try to avoid cluttering the code with null checks, but **use zero-values** instead.
  2. ...

**Happy coding! :nerd_face:**