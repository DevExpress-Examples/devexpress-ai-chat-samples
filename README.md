<!-- default badges list -->
![](https://img.shields.io/endpoint?url=https://codecentral.devexpress.com/api/v1/VersionRange/851207927/26.1.5%2B)
[![](https://img.shields.io/badge/Open_in_DevExpress_Support_Center-FF7200?style=flat-square&logo=DevExpress&logoColor=white)](https://supportcenter.devexpress.com/ticket/details/T1251539)
[![](https://img.shields.io/badge/📖_How_to_use_DevExpress_Examples-e9f6fc?style=flat-square)](https://docs.devexpress.com/GeneralInformation/403183)
[![](https://img.shields.io/badge/💬_Leave_Feedback-feecdd?style=flat-square)](#does-this-example-address-your-development-requirementsobjectives)
<!-- default badges end -->
# Blazor AI Chat - How to Add the DevExpress Blazor AI Chat Component to Your Next Blazor, MAUI, WPF, and WinForms Application

The DevExpress Blazor AI Chat component ([DxAIChat](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat)) allows you to incorporate AI-powered interactions into any Blazor/MAUI/WPF/WinForms application. Our AI Chat component ships with a variety of high impact features, including:

* [Customizable message appearance and empty message area](#customize-message-appearance-and-empty-message-area)
* [Text or markdown response](#text-or-markdown-response)
* [Manual message processing](#manual-message-processing)
* [Streaming response](#streaming-response)
* [Document quiery](#document-quiery)

## Implementation Details

This example adds a [DxAIChat](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat) to a Blazor application, customizes its settings, and integrates it into WinForms, WPF, and .NET MAUI applications.

### Register AI Service

> [!NOTE]  
> DevExpress AI-powered extensions follow the "bring your own key" principle. DevExpress does not offer a REST API and does not ship any built-in LLMs/SLMs. You need an active Azure/Open AI subscription to obtain the REST API endpoint, key, and model deployment name. Specify these variables (`AZURE_OPENAI_ENDPOINT` and `AZURE_OPENAI_API_KEY` environment variables) at application startup to register AI clients and enable DevExpress AI-powered Extensions in your application.
>
> If these environment variables are not set, the sample falls back to the DevExpress demo proxy (`https://api.devexpress.com/demo-openai`) so that you can try it out of the box. The demo proxy is rate-limited and intended for evaluation only — use your own Azure/OpenAI credentials for development.

Add the following code to the _Program.cs_ file to register the AI Chat service in your application:

```cs
using Azure.AI.OpenAI;
using DevExpress.AIIntegration;
using Microsoft.Extensions.AI;
using System.ClientModel;

string azureOpenAIEndpoint = Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT");
if (string.IsNullOrEmpty(azureOpenAIEndpoint))
    azureOpenAIEndpoint = "https://api.devexpress.com/demo-openai";//DevExpress demo proxy-server
string azureOpenAIKey = Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY");
if (string.IsNullOrEmpty(azureOpenAIKey))
    azureOpenAIKey = "DEMO";//Demo key
string deploymentName = "demo";
...
var azureClient = new AzureOpenAIClient(
    new Uri(azureOpenAIEndpoint),
    new ApiKeyCredential(azureOpenAIKey));

IChatClient chatClient = azureClient.GetChatClient(deploymentName).AsIChatClient();

builder.Services.AddDevExpressBlazor();
builder.Services.AddChatClient(chatClient);
builder.Services.AddDevExpressAI();
```

File to review: [Program.cs](./CS/DevExpress.AI.Samples.Blazor/Program.cs)

> [!Tip]
> Refer to the following help topic for instructions on registering OpenAI, Azure OpenAI, Ollama, and Semantic Kernel: [Register AI Clients](https://docs.devexpress.com/CoreLibraries/405204/ai-powered-extensions#register-ai-clients).

> [!Note]
> We use the following versions of Microsoft AI packages in our `v26.1.3+` source code:
>
> * `Microsoft.Extensions.AI` | **v10.6.0**
> * `Microsoft.Extensions.AI.OpenAI` | **v10.6.0**
> * `Azure.AI.OpenAI` | **v2.9.0-beta.1**
>
> We do not guarantee compatibility or correct operation with higher versions. Refer to the following announcement for additional information: [DevExpress.AIIntegration references stable versions of Microsoft AI packages](https://supportcenter.devexpress.com/ticket/details/t1292705/devexpress-aiintegration-references-stable-versions-of-microsoft-ai-packages).

### Add DxAIChat Component to a Blazor Application

Add `<DxAIChat>…</DxAIChat>` markup to a .razor file:

```razor
@using DevExpress.AIIntegration.Blazor.Chat
@using AIIntegration.Services.Chat;

<DxAIChat CssClass="my-chat" />
```

```css
.my-chat {
    width: 700px;
    margin: 20px;
}
```

![AIChat](AIChat.png)


File to review: [Chat.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat.razor)

### Customize Message Appearance and Empty Message Area

The [DxAIChat](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat) component includes the following message customization properties:

* [MessageTemplate](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.MessageTemplate) - specifies the template used for message bubbles.
* [MessageContentTemplate](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.MessageContentTemplate) - specifies the template used for message bubble content.
* [EmptyMessageAreaTemplate](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.EmptyMessageAreaTemplate) - specifies the template used for the empty message area.

```razor
<DxAIChat CssClass="my-chat">
    <EmptyMessageAreaTemplate>
        <div class="my-chat-ui-description">
            AI Assistant is ready to answer your questions.
        </div>
    </EmptyMessageAreaTemplate>
    <MessageTemplate>
        <div class="@GetMessageClasses(context)">
            @if(context.Typing) {
                <span>Loading...</span>
            } else {
                <div class="my-chat-content">
                    @context.Text
                </div>
            }
        </div>
    </MessageTemplate>
</DxAIChat>
```

File to review: [Chat-CustomMessage.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-CustomMessage.razor), [Chat-CustomEmptyState.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-CustomEmptyState.razor)

### Text or Markdown Response

The AI service uses plain text as the default response format.

To display rich formatted messages, set the [ResponseContentFormat](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.ResponseContentFormat) property to `Markdown`. Use a markdown processor to convert response content to HTML code.

```razor
@using Markdig;

<DxAIChat CssClass="my-chat" RenderMode="AnswerRenderMode.Markdown">
    <MessageContentTemplate>
        <div class="my-chat-content">
            @ToHtml(context.Text)
        </div>
    </MessageContentTemplate>
</DxAIChat>

@code {
    MarkupString ToHtml(string text) {
        return (MarkupString)Markdown.ToHtml(text);
    }
}
```

### Manual Message Processing

When a user sends a message to the chat, the [MessageSending](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.MessageSending) event fires. Handle the event to manually process this action. 
You can use the [Text](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.MessageSendingEventArgs.Text) event argument to access user input and call the [AppendMessageAsync](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.IAIChat.AppendMessageAsync(String--ChatRole--List-IAIChatMessageContextItem-)) method to add messages to the chat. Set the `Cancel` event argument to `true` to prevent the chat from sending the message to the AI service.

```razor
<DxAIChat CssClass="my-chat" MessageSending="MessageSending" />

@code {
    async Task MessageSending(MessageSendingEventArgs args) {
        args.Cancel = true;
        await args.Chat.AppendMessageAsync(args.Text, ChatRole.User);
        await args.Chat.AppendMessageAsync($"Processed: {args.Text}", ChatRole.Assistant);
    }
}
```

File to review: [Chat-MessageSent.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-MessageSent.razor)


### Streaming Response

After a user sends a request, the AI client generates and sends the entire response back. This operation may be time consuming. To make the chat appear more responsive, set the [UseStreaming](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.UseStreaming) property to `true`. In this instance, the AI client transmits parts of the response as it becomes available and the chat component adds these parts to the display message.

```razor
<DxAIChat CssClass="my-chat" UseStreaming="true" />
```

File to review: [Chat-Streaming.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-Streaming.razor)

### Document Quiery

The _Chat-Assistant.razor_ page answers user questions about a PDF document (a restaurant menu). The example extracts text from the document and adds the text to the chat as a system message. AI Chat does not display system messages, but includes them in the message history of every request. The AI model receives the instructions and the menu text with each user question.

Include the document in the project as an `EmbeddedResource`. Reference the `DevExpress.Document.Processor` NuGet package to extract text from the PDF document:

```xml
<PackageReference Include="DevExpress.Document.Processor" Version="26.1.*-*" />
<EmbeddedResource Include="Data\Restaurant Menu.pdf" />
```

Handle the [Initialized](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat.Initialized) event to set up the chat context:

1. Create a [PdfDocumentProcessor](https://docs.devexpress.com/OfficeFileAPI/DevExpress.Pdf.PdfDocumentProcessor) and call the [LoadDocument](https://docs.devexpress.com/OfficeFileAPI/DevExpress.Pdf.PdfDocumentProcessor.LoadDocument(System.IO.Stream-System.Boolean)) method to load the embedded PDF document.
2. Use the [Text](https://docs.devexpress.com/OfficeFileAPI/DevExpress.Pdf.PdfDocumentProcessor.Text) property to obtain the document text.
3. Call the [AppendMessageAsync](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.IAIChat.AppendMessageAsync(String--ChatRole--List-IAIChatMessageContextItem-)) method and pass the instructions, the document text, and the `ChatRole.System` role.

```razor
@using DevExpress.AIIntegration.Blazor.Chat
@using DevExpress.Pdf
@using Microsoft.Extensions.AI
@using System.Reflection

<DxAIChat CssClass="my-chat" Initialized="Initialized" ResponseContentFormat="ResponseContentFormat.Markdown" />

@code {
    const string DocumentResourceName = "DevExpress.AI.Samples.Blazor.Data.Restaurant Menu.pdf";
    const string Instructions = "You are a restaurant assistant. Answer user questions about the restaurant menu. ...";

    async Task Initialized(IAIChat chat) {
        using var stream = Assembly.GetExecutingAssembly().GetManifestResourceStream(DocumentResourceName)
            ?? throw new InvalidOperationException($"Embedded document '{DocumentResourceName}' was not found.");
        using var documentProcessor = new PdfDocumentProcessor();
        documentProcessor.LoadDocument(stream, true);
        string documentText = documentProcessor.Text;
        if (string.IsNullOrWhiteSpace(documentText))
            throw new InvalidOperationException($"Embedded document '{DocumentResourceName}' contains no extractable text.");

        await chat.AppendMessageAsync($"{Instructions}\n\nMenu:\n{documentText}", ChatRole.System);
    }
}
```

> [!NOTE]
> Every request includes the entire document text. The text counts toward the model's context window and token use, so this approach suits short documents. To search large documents or multiple documents, connect AI Chat to the OpenAI Responses API or Azure AI Projects. Refer to the following help topic for additional information: [Chat with Your Own Data](https://docs.devexpress.com/Blazor/405974/ai-powered-extensions/ai-chat-component/ai-chat-with-own-data).

Files to review:

* [Chat-Assistant.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-Assistant.razor)
* [DevExpress.AI.Samples.Blazor.csproj](./CS/DevExpress.AI.Samples.Blazor/DevExpress.AI.Samples.Blazor.csproj)

### <a name="integration"></a>Integrate AI Chat into WinForms and WPF Apps

For WinForms apps, use the WinForms `AIChatControl` control. Read the following help topic for additional information: [WinForms AI Chat Control Documentation](https://docs.devexpress.com/WindowsForms/405218/ai-powered-extensions/ai-chat-control).

For WPF apps, use the WPF `AIChatControl`. Read the following help topic for additional information: [WPF AI Chat Control Documentation](http://docs.devexpress.com/WPF/405434/ai-powered-extensions/ai-chat-control).

### Integrate AI Chat into .NET MAUI Apps

Thanks to both Blazor Hybrid technology and the BlazorWebView component, you can integrate DevExpress AI Chat ([DxAIChat](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat)) into your .NET MAUI application. Keys to implementation are as follows:

* The `ISelfEncapsulationService` interface allows you to work directly with the [DxAIChat](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat?v=24.2) component instance/properties from your desktop or mobile app.
* Built-in [DxAIChat](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat?v=24.2) wrappers initialize required Blazor Theme scripts.
* Custom CSS classes hide the built-in input field and the Send button (see _index.html_).

Folders to review: [DevExpress.AI.Samples.MAUIBlazor](./CS/DevExpress.AI.Samples.MAUIBlazor/), [DevExpress.AI.Samples.WPFBlazor](./CS/DevExpress.AI.Samples.WPFBlazor/)
For more information on how to use AI extensions in WPF apps, refer to the following help topic: [AI-powered Extensions for WPF](https://docs.devexpress.com/WPF/405223/ai-powered-extensions?v=24.2)

Folders to review: [DevExpress.AI.Samples.WinBlazor](./CS/DevExpress.AI.Samples.WinBlazor/)

## Files to Review

* [Chat.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat.razor)
* [Chat-CustomMessage.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-CustomMessage.razor)
* [Chat-CustomEmptyState.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-CustomEmptyState.razor)
* [Chat-MessageSent.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-MessageSent.razor)
* [Chat-Streaming.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-Streaming.razor)
* [Chat-Assistant.razor](./CS/DevExpress.AI.Samples.Blazor/Components/Pages/Chat-Assistant.razor)
* [Program.cs](./CS/DevExpress.AI.Samples.Blazor/Program.cs)

## Folders to Review

* [DevExpress.AI.Samples.MAUIBlazor](./CS/DevExpress.AI.Samples.MAUIBlazor/)
* [DevExpress.AI.Samples.WinBlazor](./CS/DevExpress.AI.Samples.WinBlazor/)
* [DevExpress.AI.Samples.WPFBlazor](./CS/DevExpress.AI.Samples.WPFBlazor/)

## Documentation

* [DevExpress AI-powered Extensions for Blazor](https://docs.devexpress.com/Blazor/405228/ai-powered-extensions)
* [DevExpress Blazor AI Chat Control](https://docs.devexpress.com/Blazor/DevExpress.AIIntegration.Blazor.Chat.DxAIChat)
* [Create a Blazor Hybrid Project](https://docs.devexpress.com/Blazor/404118/get-started/create-project-hybrid)

## Online Demo

* [AI-powered Extensions: AI Chat](https://demos.devexpress.com/blazor/AI/Chat#Overview)

## More Examples

* [Rich Text Editor and HTML Editor for Blazor — How to integrate AI-powered extensions](https://github.com/DevExpress-Examples/blazor-ai-integration-to-text-editors)
* [Blazor Grid and Report Viewer — Incorporate an AI Assistant (Azure OpenAI) in your next DevExpress-powered Blazor app](https://github.com/DevExpress-Examples/blazor-grid-and-report-viewer-integrate-ai-assistant)

<!-- feedback -->
## Does This Example Address Your Development Requirements/Objectives?

[<img src="https://www.devexpress.com/support/examples/i/yes-button.svg"/>](https://www.devexpress.com/support/examples/survey.xml?utm_source=github&utm_campaign=devexpress-ai-chat-samples&~~~was_helpful=yes) [<img src="https://www.devexpress.com/support/examples/i/no-button.svg"/>](https://www.devexpress.com/support/examples/survey.xml?utm_source=github&utm_campaign=devexpress-ai-chat-samples&~~~was_helpful=no)

(you will be redirected to DevExpress.com to submit your response)
<!-- feedback end -->
