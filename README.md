# ChatAppLocalAI

A simple C# console application that provides an interactive chat interface with a local AI model using Ollama.

## Features

- Interactive console-based chat interface
- Maintains conversation history for context-aware responses
- Streaming responses for real-time AI output
- Uses the phi3:mini model via Ollama

## Prerequisites

- .NET 9.0 SDK
- Ollama installed and running locally
- The phi3:mini model downloaded in Ollama

## Setup

1. **Install Ollama** (if not already installed):
   - Visit [https://ollama.ai](https://ollama.ai) and follow installation instructions
   - Start Ollama service

2. **Download the phi3:mini model**:
   ```bash
   ollama pull phi3:mini
   ```

3. **Ensure Ollama is running**:
   ```bash
   ollama serve
   ```
   The service should be available at `http://localhost:11434`

## Building and Running

1. **Restore dependencies**:
   ```bash
   dotnet restore
   ```

2. **Build the project**:
   ```bash
   dotnet build
   ```

3. **Run the application**:
   ```bash
   dotnet run
   ```

## Usage

1. Start the application
2. Enter your prompts when prompted with "Your prompt:"
3. The AI will respond with streaming output
4. Continue the conversation - the chat history is maintained for context
5. Press `Ctrl+C` to exit

## Dependencies

- **OllamaSharp** (5.3.4): .NET client for Ollama API
- **Microsoft.Extensions.AI.Abstractions** (9.7.1): AI abstractions framework

## Project Structure

- [`Program.cs`](Program.cs): Main application logic with chat loop
- [`LocalAI.csproj`](LocalAI.csproj): Project configuration and dependencies
- [`ChatAppLocalAI.sln`](ChatAppLocalAI.sln): Visual Studio solution file

## Configuration

The application is configured to:
- Connect to Ollama at `http://localhost:11434/`
- Use the `phi3:mini` model
- Maintain full conversation history for context

To use a different model, modify the model name in [`Program.cs`](Program.cs):
```csharp
new OllamaApiClient(new Uri("http://localhost:11434/"), "your-model-name");
```