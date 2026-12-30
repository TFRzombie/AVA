# AVA for Ollama

AVA 1.1 is an uncensored (abliterated) Qwen 3.5 9B model for Ollama.

**The model file is 6.2 GB. GitHub limits each release file to 2 GB. So the model is in 4 parts in the Releases page.**

Download page: https://github.com/TFRzombie/AVA/releases/tag/v1.1

## Steps

1. Install Ollama from https://ollama.com/download
2. Download all 4 parts from the Releases page: `ava.gguf.part00`, `ava.gguf.part01`, `ava.gguf.part02`, `ava.gguf.part03`.
3. Make a new folder. Put the 4 parts and `Modelfile` from this repo in it.
4. Join the parts in that folder.

   Windows (Command Prompt):

   ```
   copy /b ava.gguf.part00+ava.gguf.part01+ava.gguf.part02+ava.gguf.part03 ava.gguf
   ```

   Windows (PowerShell):

   ```
   Get-Content ava.gguf.part00, ava.gguf.part01, ava.gguf.part02, ava.gguf.part03 -AsByteStream -Raw | Set-Content ava.gguf -AsByteStream
   ```

   Linux/Mac:

   ```
   cat ava.gguf.part* > ava.gguf
   ```

5. Check the size of `ava.gguf`. It must be 6,594,462,816 bytes.
6. Open a terminal in that folder and run:

   ```
   ollama create ava -f Modelfile
   ```

7. Run the model:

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

To skip step 6, you can also copy the file into `blobs` by hand:
- Put the file in `<models folder>\blobs\` and name it `sha256-afb54ad43a39f947407f5cabc59856348d70e072baa5c62d436332157c151bcd`
- Run `ollama create ava -f Modelfile` anyway. Ollama will reuse the file and not copy it again.
