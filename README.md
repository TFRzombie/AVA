# AVA for Ollama

AVA 1.1 is an uncensored (abliterated) Qwen 3.5 9B model for Ollama.

**The model file is 6.2 GB. It is too big for GitHub, so it is not in this repo.** You must get `ava.gguf` another way.

## Steps

1. Install Ollama from https://ollama.com/download
2. Make a new folder. Put `Modelfile` from this repo in it.
3. Put the AVA model file in the same folder. Rename it to `ava.gguf`.
4. Open a terminal in that folder and run:

   ```
   ollama create ava -f Modelfile
   ```

5. Run the model:

   ```
   ollama run ava
   ```

## Where Ollama keeps the file

Ollama copies `ava.gguf` into its models folder when you run `ollama create`.
The default models folder is:

- Windows: `C:\Users\<you>\.ollama\models`
- Linux/Mac: `~/.ollama/models`

If you use a custom folder, set the `OLLAMA_MODELS` environment variable to that path.
For example: `setx OLLAMA_MODELS C:\OllamaModels`

To skip step 4, you can also copy the file into `blobs` by hand:
- Put the file in `<models folder>\blobs\` and name it `sha256-afb54ad43a39f947407f5cabc59856348d70e072baa5c62d436332157c151bcd`
- Run `ollama create ava -f Modelfile` anyway. Ollama will reuse the file and not copy it again.
