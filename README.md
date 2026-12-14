# ![Configuring local inference](docs/inference.png)

If a model works fine when I talk to the server directly and starts repeating itself when I use it through a client, I'd like to see exactly what the client sent.

## Reproduce it

Use a test conversation with no personal data. Save it up to the point where the replies start to differ. Run it both ways against the same server.

| Compare | What to look for |
| --- | --- |
| Messages | Did the client add a system prompt, tools or an earlier reply? |
| Tokens | Did the server apply the chat template a second time? |
| Sampling | Which settings did the server actually use? |
| Context | How much space was available to this conversation? |

One useful place to look is the very end of the prompt. The text you typed can be identical in both cases and the model can still be starting its reply from a different sequence of tokens.

## Try it

> Compare a direct request with one from my client. Find the first difference, change one thing and run it again. Leave my saved settings alone.

[Read the skill](SKILL.md) · [Diagnose a failure](SKILL.md#4-diagnose-the-first-failure) · [References](SKILL.md#references)

## Use the skill

Open [SKILL.md](SKILL.md) to read the instructions. To install it in a project that supports the Agent Skills format, run this from the project root.

```sh
mkdir -p .agents/skills
git clone https://github.com/jeremysball/configuring-local-inference.git .agents/skills/configuring-local-inference
```

[MIT license](LICENSE.md)
