# Overview
In this page, we will talk about the technical details about OpenAI API, language models, embeddings, and other technical stuff.
# Table of Contents
- [Embeddings Overview](https://github.com/LagPixelLOL/ChatGPTCLIBot/wiki/Technical-Talks#embeddings-overview)
- [Streaming Overview](https://github.com/LagPixelLOL/ChatGPTCLIBot/wiki/Technical-Talks#streaming-overview)
# Embeddings Overview
In this section, we will discuss embeddings, how to implement them in any programming language, and their weaknesses. 
## What Are Embeddings
Embeddings are ordered lists of numbers, also known as vectors. They possess the power to capture complex relationships between elements, making them particularly useful for various applications. Take these two sentences as an example:

**Sentence 1**: `I am hungry.` \
**Sentence 2**: `I can eat a whole cow.`

Both sentences convey a similar meaning, but how do we determine their similarity programmatically? This is where embeddings come to the rescue. By representing each sentence as an embedding, we can calculate their similarity through mathematical operations like [cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity), which only depends on the angle between two vectors and not their magnitudes.

A typical use case for cosine similarity is in [information retrieval](https://en.wikipedia.org/wiki/Information_retrieval) and [text mining](https://en.wikipedia.org/wiki/Text_mining). Each word is assigned a different coordinate, and a document is represented by the vector of the numbers of occurrences of each word in the document. This allows cosine similarity to be used as a measure for determining how similar two documents are in terms of subject matter, independent of document length.
## How To Get Embeddings
To obtain embeddings for texts, several methods are available. However, using an AI model like `text-embedding-ada-002` from OpenAI is recommended due to its accuracy. To use the OpenAI API to get embeddings, follow these steps:
1. Get an API key from [OpenAI](https://platform.openai.com/account/api-keys).
2. Make an HTTP `POST` request to `https://api.openai.com/v1/embeddings`.

Example curl command:
```sh
curl https://api.openai.com/v1/embeddings -H "Authorization: Bearer REPLACE_THIS_WITH_YOUR_API_KEY" -H "Content-Type: application/json" -d "{\"input\":\"Hello world!\",\"model\":\"text-embedding-ada-002\"}"
```
Python example using OpenAI library:
```python
import os
import openai

openai.api_key = os.getenv("OPENAI_API_KEY")

response = openai.Embedding.create(
    model="text-embedding-ada-002",
    input="Hello world!"
)
```
JavaScript example using OpenAI Node.js library:
```javascript
const { Configuration, OpenAIApi } = require("openai");

const configuration = new Configuration({
    apiKey: process.env.OPENAI_API_KEY,
});

const openai = new OpenAIApi(configuration);

const response = await openai.createEmbedding({
    model: "text-embedding-ada-002",
    input: "Hello world!",
});
```
Upon completing the `POST` request, the API will return a JSON object like the following:
```js
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "embedding": [
        0.0023064255,
        -0.009327292,
        //...(1536 floats total for text-embedding-ada-002)
        -0.0028842222
      ],
      "index": 0
    }
  ],
  "model": "text-embedding-ada-002",
  "usage": {
    "prompt_tokens": 3,
    "total_tokens": 3
  }
}
```
Parse the `"embedding"` part and store the numbers in a list, such as `std::vector<float>` in C++, `ArrayList<Float>` in Java, or similar dynamic arrays in other languages. 

For more information about the API endpoint, refer to the [API documentation](https://platform.openai.com/docs/api-reference/embeddings/create).
## How To Calculate Similarity
To calculate similarity between two embeddings, you need to implement a function that takes two vectors(or lists) as arguments and returns the similarity as a float or a double. One common approach is using the cosine similarity method.

**Here are example functions in C++, Python, and JavaScript**: \
Here's the example function in C++:
```cpp
double cosine_similarity(const std::vector<float>& vec_a, const std::vector<float>& vec_b) {
    if (vec_a.empty() || vec_a.size() != vec_b.size()) { //No need to check vec_b.empty(), the size check will cover it.
        throw std::invalid_argument("Vectors for cosine similarity must be non-empty and of the same size.");
    }
    double dot_product = 0;
    double norm_a = 0;
    double norm_b = 0;
    for (size_t i = 0; i < vec_a.size(); i++) {
        dot_product += vec_a[i] * vec_b[i];
        norm_a += pow(vec_a[i], 2);
        norm_b += pow(vec_b[i], 2);
    }
    //Prevent division by 0.
    return norm_a == 0 || norm_b == 0 ? 0 : dot_product / (sqrt(norm_a) * sqrt(norm_b));
}
```
Here's the example function in python translated from C++ by GPT-4:
```py
import math

def cosine_similarity(vec_a, vec_b):
    if not vec_a or len(vec_a) != len(vec_b):
        raise ValueError("Vectors for cosine similarity must be non-empty and of the same size.")
    
    dot_product = 0
    norm_a = 0
    norm_b = 0
    for i in range(len(vec_a)):
        dot_product += vec_a[i] * vec_b[i]
        norm_a += vec_a[i]**2
        norm_b += vec_b[i]**2

    return 0 if norm_a == 0 or norm_b == 0 else dot_product / (math.sqrt(norm_a) * math.sqrt(norm_b))
```
Here's the example function in JavaScript translated from C++ by GPT-4:
```javascript
function cosine_similarity(vec_a, vec_b) {
    if (!vec_a || vec_a.length !== vec_b.length) {
        throw new Error("Vectors for cosine similarity must be non-empty and of the same size.");
    }
    let dot_product = 0;
    let norm_a = 0;
    let norm_b = 0;
    for (let i = 0; i < vec_a.length; i++) {
        dot_product += vec_a[i] * vec_b[i];
        norm_a += Math.pow(vec_a[i], 2);
        norm_b += Math.pow(vec_b[i], 2);
    }
    return norm_a === 0 || norm_b === 0 ? 0 : dot_product / (Math.sqrt(norm_a) * Math.sqrt(norm_b));
}
```
**Step-by-step explanation**:
1. Check if both input vectors are non-empty and have the same size; if not, raise an error(ValueError in Python and Error in JavaScript).
2. Initialize three variables: `dot_product`, `norm_a`, and `norm_b` with the value 0. These will be used to store the dot product, the sum of squares of elements of `vec_a`, and the sum of squares of elements of `vec_b`, respectively.
3. Iterate through both vectors. For each pair of elements, add their product to `dot_product`, and add the square of each element to their respective `norm_a` and `norm_b`.
4. After the loop, check if either `norm_a` or `norm_b` is 0. If so, return 0(to avoid division by 0). Otherwise, calculate the cosine similarity by dividing `dot_product` by the product of the square roots of `norm_a` and `norm_b`.

The cosine similarity ranges from -1 to 1, with -1 meaning the vectors are diametrically opposed, 0 meaning they are orthogonal(not correlated), and 1 meaning they are perfectly aligned. \
From my experiments, if the similarity is greater than 0.8, the 2 vectors can be considered similar.
## How To Implement Long-Term Memory To ChatBots
Now that you know how to get the embeddings and calculate similarity, we can explore how to implement long-term memory in chatbots using OpenAI's language models and their API.

The OpenAI chat completions API uses a conversation-like request body. The HTTP `POST` payload has the following structure:
```js
{
  "model": "gpt-4", //Set the model, you can set it to gpt-3.5-turbo, gpt-4 or gpt-4-32k.
  "messages": [ //Messages array.
    {"role": "system", "content": "settings for the chat"}, //You can use "user" role for your settings, should work better for gpt3.5.
    {"role": "user", "content": "chat history 1"}, //You need to pass all your chat history to let the model "recall" what happened before.
    {"role": "assistant", "content": "api response 1"}, //You need to provide the model's response too, thats what "assistant" role is for.
    {"role": "user","content": "your current prompt"} //Your current prompt.
  ],
  "temperature": 1.0, //Temperature parameter, higher means more creative and random output.
  "max_tokens": 500, //The maximum token count the model can generate.
  "top_p": 1.0, //Considers tokens in top_p probability, affects output.
  "frequency_penalty": 0.0, //Affects repetition in text, range -2.0 to 2.0.
  "presence_penalty": 0.6 //Controls new topic introduction, range -2.0 to 2.0.
}
```
From the comments in the JSON example above, you can understand the structure of the payload.

Most language models are stateless and have a maximum token limit. Hence, you can't provide every past chat exchange(prompt-completion pair) to them, as it would exceed the limit. A workaround to overcome this limitation involves providing only similar and relevant chat exchanges within the `"system"` role message. 

First, create a class called `Exchange` with four fields: `input`, `input_embeddings`, `response`, and `response_embeddings`. Optionally, include the timestamp of the chat exchange. Then, create a list(e.g., `std::vector<Exchange> chat_history;`) to store all your chat history. After receiving every response from the language model, add your input(prompt) and its response(completion) along with their corresponding embeddings to the list. Whenever the user enters a new input, get the embeddings of the input, search for the highest similarity exchanges(x amount), and include these exchanges' texts to the system message. Remember that embeddings are only for searching the similarity—do not pass the embeddings to the language models, only the corresponding texts.

For larger projects or those that require a significant amount of embeddings, consider using vector databases like [Pinecone](https://www.pinecone.io/) or [Weaviate](https://weaviate.io/) to store and retrieve your embeddings. These services offer fast embeddings searching on their end, allowing you to save on computing costs. However, they may require payment and additional API calls, which may be impractical for smaller projects. For smaller projects, you can either use JSON to store chat histories and embeddings or self-host a vector database.
## How To Implement Q&A With Documents To ChatBots
This section focuses on parsing and splitting document files for implementing Q&A with documents in chatbots. The storing and searching process is similar to the long-term memory implementation mentioned in the previous section.
### Understanding Tokens
Tokens in language models represent the smallest units of meaning within a text, used by the model to process, generate, and understand language. Tokens can be single characters, words, or subwords, depending on the model's design. In natural language processing(NLP), tokenization is the process of breaking text into tokens. These tokens are then used as input for language models, enabling them to analyze syntax, semantics, and context to generate accurate and coherent responses.
### Parsing Document Files Using Tokens
To parse a large document file into smaller snippets, follow these steps:
1. Check if the input text is empty or contains only spaces, or if the number of tokens per chunk is less than or equal to 0. If any of these conditions are true, return an empty list since no further processing is required.
2. Pre-check if the input text has a valid UTF-8 encoding. If not, throw an "Invalid UTF-8 encoding" error.
3. Initialize the tokenizer and get a set of tokens that contain punctuation marks.
4. Convert the input text into a list of tokens using the tokenizer.
5. Create a while loop to process the tokens while there are still tokens left in the list.
6. Within the while loop, calculate the size of the current chunk by taking the minimum of tokens per chunk and the total number of tokens left in the token list.
7. Create a new chunk with the calculated size from the original token list.
8. If the chunk is empty, remove the tokens from the token list according to the chunk size and proceed to the next iteration of the while loop.
9. Create a nested loop to ensure the chunk represents a valid UTF-8 sequence to avoid splitting multi-byte characters. If a character is split, expand the chunk until it forms a valid UTF-8 encoding.
10. Remove tokens from the end of the chunk until the last token that contains a punctuation mark is found. Perform this removal only if the chunk size is large enough.
11. Decode the chunk back to a text string, and skip the current iteration if the decoded text is empty or contains only spaces.
12. Process the decoded text by removing leading and trailing whitespace and replacing multiple newlines with a single space.
13. Append the processed text chunk to the final list of chunks.
14. Remove the tokens corresponding to the current chunk from the token list.
15. Repeat steps 6-14 until all tokens have been processed.
16. If there are still tokens left, decode them back to a text string, process the string, and append it to the final list of chunks.
17. Return the final list of text chunks.

If your document contains images, either remove them or convert them into texts using an image-to-text AI model. When you have all the snippets, get the embeddings for each snippet and store them somewhere. When the user enters an input, search for similar snippets through the embeddings and include the similar and relevant snippets' texts within the system message for the language model to reference.
## Weakness Of Embeddings
While embeddings are powerful, they have certain limitations. Below are some issues encountered during testing in this project:
1. **Generality**: Embeddings AI models can be too generic. For example, if a document contains '$' everywhere but they have nothing to do with currency or money, any user input related to money will make every snippet seem similar, causing relevant snippets to be overlooked.
2. **Emotions and Thoughts**: Embeddings mainly match similarity of texts without considering the underlying emotions or thoughts. For example, "I have a cat." and "What did I say?" have low similarity, but in actual chatting, you might want to match these two. Current embeddings can't do this.
3. **Summarization**: Embeddings are not suitable for summarization tasks, as these tasks require the entire context at once, and the model's token limit restricts this approach.
4. **Contextual Questions**: Asking questions that require contextual understanding like "How many chapters does this book have?" is not suitable for embeddings, as they match similarity. If your provided document doesn't explicitly mention the number of chapters, the language model may make things up.
5. **Explicitness**: Treat document-based Q&A like a refined search engine. Although it's better than traditional searching methods, it's not perfect. Specifying things explicitly is crucial. For instance, "What did Bob do in New York at Central Park?" is much more effective than a vague question like "What did Bob do?".

By being aware of these limitations, you can get better results and manage your expectations when using embeddings in your projects.
# Streaming Overview
In this section, we will discuss streaming from the OpenAI API, and how to implement it.
## What Are Streams
In the context of the OpenAI API, streams refer to server-sent events that provide dynamic, real-time updates. With streaming, responses are displayed one token at a time, as if someone were typing them out. This offers users an enhanced interactive experience due to several advantages over standard API responses:
1. **Speed**: While the overall response time remains the same, streaming creates a perception of faster interaction, as users receive and read part of the response while the rest of it is being generated.
2. **Control**: Streaming responses empower users to exercise more control over chatbot behavior. If the AI-generated reply starts to seem off-topic, repetitive, or goes into a loop, users can choose to cancel it midway. This feature not only helps users communicate more effectively with the chatbot, but also saves on API usage costs.
3. **Natural Interaction**: As streaming responses mimic human-like typing, they make conversations with the chatbot feel more natural and engaging. This enhanced user experience can ultimately lead to better adoption of AI-driven chatbot solutions.

By incorporating streaming responses into your OpenAI API-powered chatbot, you can offer users a more personalized and interactive communication experience.
## How To Handle SSE Generally
Server-Sent Events(SSE) is a technology that enables web servers to push updates or messages to a client in real-time. Unlike WebSockets, SSE utilizes a single HTTP connection to send updates only from the server to the client. This feature provides an efficient and straightforward way to deliver updates without the need for the client to continuously poll the server.
### Example: Python
Here's an example of handling SSE using Python with the `sseclient` library: \
First, install the `sseclient` package:
```bash
pip install sseclient
```
Next, create a Python script to connect to the SSE endpoint:
```python
from sseclient import SSEClient

url = 'https://api.example.com/events'
sse = SSEClient(url)

for event in sse.events():
    print(f"Received event: {event.event} with data: {event.data}")
```
This script will connect to the `https://api.example.com/events` endpoint and print the received event with its data.
### Example: Node.js
Here's an example of handling SSE using Node.js with the `eventsource` library: \
First, install the `eventsource` package:
```bash
npm install eventsource
```
Next, create a JavaScript file to connect to the SSE endpoint:
```javascript
const EventSource = require('eventsource');

const url = 'https://api.example.com/events';
const sse = new EventSource(url);

sse.addEventListener('message', (event) => {
    console.log(`Received event: ${event.type} with data: ${event.data}`);
});
```
This script will connect to the `https://api.example.com/events` endpoint and print the received event with its data.

With these examples, you can now effectively handle SSE in your applications using Python or Node.js. Remember to replace the example URL with your own server's SSE endpoint.
## Streaming With OpenAI API
[Still work in progress!]