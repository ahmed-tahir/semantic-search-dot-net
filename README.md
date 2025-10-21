# semantic-search-dot-net
This is a simple Semantic Search console app implementation in .NET Core using the Microsoft.Extensions.AI library from Microsoft and Ollama. 
By using Microsoft.Extensions.AI, developers can avoid writing low-level code to interact with AI models.
Ollama is an open-source tool that allows users to run powerful large language models (LLMs) locally on their own computer, rather than relying on cloud services.

Pre-requisites:
1. Ollama for Windows
2. Ollama CLI
3. LLM model(For this implementation I chose 'all-minilm', but you can choose anything)

Packages:
1. Microsoft.Extensions.AI
2. OllamaSharp
3. System.Numerics.Tensors

Steps:
1. Download Ollama for Windows. This downloads both GUI client & CLI.
2. To make sure ollama was installed correctly, open any terminal application & type the below command:
'ollama'
If you see an output, it means ollama was installed successfully. If not, then please reinstall it again.
3. Download any model(LLM) of your choice locally on your computer. To do so, run the below command:
'ollama pull <model_name>'
eg: 'ollama pull all-minilm'
4. Once installed, run the following command to see whether the model was installed properly or not:
'ollama list'
It shows all the list of models installed/available on your system. 
5. Now start your local Ollama server by running:(Ignore the error)
'ollama serve'
6. Run your model using the below command:(Ignore the error)
'ollama run <model_name>'
eg: ollama run all-minilm
7. Install the .NET packages in Visual Studio(VS) that are listed above in the packages section.
8. Run your .NET application using VS.
9. The console window should pop-up prompting for a user input.
10. To stop the model, run the below command:
'ollama stop <model_name>'
eg: ollama stop all-minilm