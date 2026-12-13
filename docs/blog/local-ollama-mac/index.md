# How to connect Flare to a local Ollama model

Start Ollama on your Mac, install a local model and choose the Ollama preset in Flare’s provider settings. The default address is http://localhost:11434/v1.

[Flare](https://aayush9029.github.io/flare-releases/blog/local-ollama-mac/) · Aayush Pokharel · 2026-12-12

The simplest way to diagnose a local chat setup is to work from the model outwards. First check that the model can answer on its own. Then check that Flare can reach the same server.

## Check the local model in Terminal

Install [Ollama for macOS](https://ollama.com/download/mac) and open it. Follow the [Ollama quickstart](https://docs.ollama.com/quickstart) to download a model that fits your Mac. Choose one that runs locally if you want the inference to happen on your computer.

Run this command to see what is installed.

```sh
ollama list
```

Copy a name from the first column, including the tag after the colon. Run `ollama run` followed by that name and ask a short question. For a first check, try “Reply with the names of two Canadian lakes.” Once you have an answer, enter `/bye` to leave the chat.

## Add the server in Flare

1. Open [Flare](https://aayush9029.github.io/flare-releases/) and press ⌘,. Go to **Providers → Add Endpoint**.
2. Open **Use a preset** and choose **Ollama**.
3. Check that **Base URL** reads `http://localhost:11434/v1`. The standard local server accepts requests without a key. Leave the optional key field empty for that setup.
4. Click **Verify & Save**. Select the endpoint and the same model you just tested in Terminal.
5. Start a new chat with ⌘N. Check the provider and model below the field and ask the same question.

## What if the model list is empty?

Try the model listing directly from the Mac running Flare.

```sh
curl http://localhost:11434/v1/models
```

If the connection fails, check that Ollama is running and listening on the expected port. If the response contains an empty list, compare it with `ollama list`. Make sure both commands are talking to the same installation.

If you can see the model in Terminal but verification fails, compare the saved address with [Ollama’s OpenAI compatibility guide](https://docs.ollama.com/api/openai-compatibility). Flare appends the request path to the base. Entering a full path ending in `/chat/completions` puts the model listing at the wrong address.

Finally, remember that `localhost` means the Mac running Flare. A server on a second computer needs a different address. Review where that server runs its models before sending a private document.
