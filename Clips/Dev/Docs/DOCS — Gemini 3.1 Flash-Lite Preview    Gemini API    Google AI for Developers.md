---
url: https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite-preview
clipped: 2026-03-11
product: Gemini API
tags:
  - gemini
  - api
  - llm
  - multimodal
  - flash-lite
version:
---
# Gemini 3.1 Flash-Lite Preview  |  Gemini API  |  Google AI for Developers

🔗 [Docs](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite-preview) · 📦 **Product:** Gemini 3.1 Flash-Lite Preview · 🔢 **Version:** 

---

## 🤖 What This Page Covers
> This page provides documentation and use cases for the Gemini 3.1 Flash-Lite model, Google's most cost-efficient and fastest multimodal model. It enables developers to implement lightweight, high-volume tasks like translation, transcription, document processing, and model routing using specific API configurations.

## ⚡ Quick Reference
- `client.models.generate_content`: Core method for model inference.
- `client.files.upload`: Method for uploading multimodal assets (audio, etc.).
- `config.system_instruction`: Constrains model output behavior.
- `config.response_json_schema`: Enforces structured JSON output (e.g., Pydantic).
- `config.thinking_config`: Enables/configures step-by-step reasoning.

## 💻 Key Code Examples

\["`gemini-3.1-flash-lite-preview`","`Preview: gemini-3.1-flash-lite-preview`","
```
text = \"Hey, are you down to grab some pizza later? I'm starving!\"\n\nresponse = client.models.generate_content(\n    model=\"gemini-3.1-flash-lite-preview\",\n    config={\n        \"system_instruction\": \"Only output the translated text\"\n    },\n    contents=f\"Translate the following text to German: {text}\"\n)\n\nprint(response.text)\n
```
","`text = \"Hey, are you down to grab some pizza later? I'm starving!\"\n\nresponse = client.models.generate_content(\n    model=\"gemini-3.1-flash-lite-preview\",\n    config={\n        \"system_instruction\": \"Only output the translated text\"\n    },\n    contents=f\"Translate the following text to German: {text}\"\n)\n\nprint(response.text)\n`","
```
# URL = \"https://storage.googleapis.com/generativeai-downloads/data/State_of_the_Union_Address_30_January_1961.mp3\"\n\n# Upload the audio file to the GenAI File API\nuploaded_file = client.files.upload(file='sample.mp3')\n\nprompt = 'Generate a transcript of the audio.'\n\nresponse = client.models.generate_content(\n  model=\"gemini-3.1-flash-lite-preview\",\n  contents=[prompt, uploaded_file]\n)\n\nprint(response.text)\n
```
","`# URL = \"https://storage.googleapis.com/generativeai-downloads/data/State_of_the_Union_Address_30_January_1961.mp3\"\n\n# Upload the audio file to the GenAI File API\nuploaded_file = client.files.upload(file='sample.mp3')\n\nprompt = 'Generate a transcript of the audio.'\n\nresponse = client.models.generate_content(\n  model=\"gemini-3.1-flash-lite-preview\",\n  contents=[prompt, uploaded_file]\n)\n\nprint(response.text)\n`","
```
from pydantic import BaseModel, Field\n\nprompt = \"Analyze the user review and determine the aspect, sentiment score, summary quote, and return risk\"\ninput_text = \"The boots look amazing and the leather is high quality, but they run way too small. I'm sending them back.\"\n\nclass ReviewAnalysis(BaseModel):\n    aspect: str = Field(description=\"The feature mentioned (e.g., Price, Comfort, Style, Shipping)\")\n    summary_quote: str = Field(description=\"The specific phrase from the review about this aspect\")\n    sentiment_score: int = Field(description=\"1 to 5 (1=worst, 5=best)\")\n    is_return_risk: bool = Field(description=\"True if the user mentions returning the item\")\n\nresponse = client.models.generate_content(\n    model=\"gemini-3.1-flash-lite-preview\",\n    contents=[prompt, input_text],\n    config={\n        \"response_mime_type\": \"application/json\",\n        \"response_json_schema\": ReviewAnalysis.model_json_schema(),\n    },\n)\n\nprint(response.text)\n
```
","`frompydanticimport BaseModel, Field\n\nprompt = \"Analyze the user review and determine the aspect, sentiment score, summary quote, and return risk\"\ninput_text = \"The boots look amazing and the leather is high quality, but they run way too small. I'm sending them back.\"\n\nclassReviewAnalysis(BaseModel):\n    aspect: str =

## ⚠️ Gotchas & Notes
- **Preview Phase:** The model is currently in preview, implying potential changes or instability.
- **Feature Limitations:** Does not support audio generation, computer use, live API, or Google Maps grounding.
- **Input Limits:** Max input token limit is 1,048,576; output is 65,536 tokens.

---

## 📄 Full Content

\["

\\n

\\n

\\n \\n
- On this page
- [gemini-3.1-flash-lite-preview](\"#gemini-31-flash-lite-preview\")
- [Developer guide](\"#developer_guide\")
\\n \\n \\n

\\n

\\n \\n \\n \\n\\n\\n\\n\\n\\n\\n\\n\\n\\n\\n\\n\\n

\\n \\n \\n \\n

\\n

\\n

\\n Announcing [Gemini Embedding 2](\"/gemini-api/docs/embeddings\"), our first fully multimodal embedding model.\\n

\\n

\\n

\\n \\n \\n \\n\\n

\\n \\n \\n
\\n \\n- \\n \\n \\n \\n \\n \\n [\\n \\n Home\\n \\n](\"https://ai.google.dev/\") \\n \\n \\n \\n
\\n \\n- \\n \\n \\n
	\\n \\n \\n \\n \\n \\n [\\n \\n Gemini API\\n \\n](\"https://ai.google.dev/gemini-api\") \\n \\n \\n \\n
\\n \\n- \\n \\n \\n
	\\n \\n \\n \\n \\n \\n [\\n \\n Docs\\n \\n](\"https://ai.google.dev/gemini-api/docs\") \\n \\n \\n \\n
\\n \\n
\\n \\n \\n

Was this helpful?

\\n \\n \\n

\\n \\n \\n\\n  \\n\\n \\n

# \\n Gemini 3.1 Flash-Lite Preview\\n \\n

\\n

\\n  \\n

\\n

\\n \\n \\n

\\n

\\n \\n \\n \\n

\\n

\\n \\n\\n
- On this page
- [gemini-3.1-flash-lite-preview](\"#gemini-31-flash-lite-preview\")
- [Developer guide](\"#developer_guide\")
\\n \\n \\n

\\n\\n \\n \\n \\n

\\n

\\n\\n

\\n\\n\\n\\n

Our most cost-efficient multimodal model, offering the fastest performance for\\nhigh-frequency, lightweight tasks. Gemini 3.1 Flash-Lite is best for high-volume\\nagentic tasks, simple data extraction, and extremely low-latency applications\\nwhere budget and speed are the primary constraints.

\\n\\n

\\n [Try in Google AI Studio](\"https://aistudio.google.com/prompts/new_chat?model=gemini-3.1-flash-lite-preview\")\\n

\\n\\n

## gemini-3.1-flash-lite-preview

\\n\\n

\\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n \\n

| Property | Description |
| --- | --- |
| id\_cardModel code | `gemini-3.1-flash-lite-preview` |
| saveSupported data types | \\n  \\n  **Inputs**  \\n  Text, Image, Video, Audio, and PDF  \\n  \\n  \\n  **Output**  \\n  Text  \\n  \\n |
| token\_autoToken limits<sup><a href="\&quot;/gemini-api/docs/tokens\&quot;" rel="\&quot;footnote\&quot;">[*]</a></sup> | \\n  \\n  **Input token limit**  \\n  1,048,576  \\n  \\n  \\n  **Output token limit**  \\n  65,536  \\n  \\n |
| handymanCapabilities | \\n  \\n  **Audio generation**  \\n  Not supported  \\n  \\n  \\n  **Batch API**  \\n  Supported  \\n  \\n  \\n  **Caching**  \\n  Supported  \\n  \\n  \\n  **Code execution**  \\n  Supported  \\n  \\n  **Computer use**  \\n  Not supported  \\n  \\n  \\n  **File search**  \\n  Supported  \\n  \\n  \\n  **Function calling**  \\n  Supported  \\n  \\n  \\n  **Grounding with Google Maps**  \\n  Not supported  \\n  \\n  \\n  **Image generation**  \\n  Not supported  \\n  \\n  \\n  **Live API**  \\n  Not supported  \\n  \\n  \\n  **Search grounding**  \\n  Supported  \\n  \\n  \\n  **Structured outputs**  \\n  Supported  \\n  \\n  \\n  **Thinking**  \\n  Supported  \\n  \\n  \\n  **URL context**  \\n  Supported  \\n  \\n |
| 123Versions | \\n  \\n Read the [model version patterns](\"/gemini-api/docs/models/gemini#model-versions\") for more details.\\n \\n- `Preview: gemini-3.1-flash-lite-preview` \\n \\n  \\n |
| calendar\_monthLatest update | March 2026 |
| cognition\_2Knowledge cutoff | January 2025 |

\\n\\n

## Developer guide

\\n\\n

Gemini 3.1 Flash-Lite is best at handling straightforward tasks at significant\\nscale. Here are some use cases best suited for Gemini 3.1 Flash-Lite:

\\n\\n
\\n- **Translation**: Fast, cheap, high-volume translation, such as processing\\nchat messages, reviews, and support tickets at scale. You can use system\\ninstructions to constrain output to only the translated text with no extra\\ncommentary:
	\\n
	```
	text = \"Hey, are you down to grab some pizza later? I'm starving!\"\n\nresponse = client.models.generate_content(\n    model=\"gemini-3.1-flash-lite-preview\",\n    config={\n        \"system_instruction\": \"Only output the translated text\"\n    },\n    contents=f\"Translate the following text to German: {text}\"\n)\n\nprint(response.text)\n
	```
\\n- **Transcription**: Process recordings, voice notes, or any audio content\\nwhere you need a text transcript without spinning up a separate\\nspeech-to-text pipeline. Supports multimodal inputs, so you can pass audio\\nfiles directly for transcription:
	\\n
	```
	# URL = \"https://storage.googleapis.com/generativeai-downloads/data/State_of_the_Union_Address_30_January_1961.mp3\"\n\n# Upload the audio file to the GenAI File API\nuploaded_file = client.files.upload(file='sample.mp3')\n\nprompt = 'Generate a transcript of the audio.'\n\nresponse = client.models.generate_content(\n  model=\"gemini-3.1-flash-lite-preview\",\n  contents=[prompt, uploaded_file]\n)\n\nprint(response.text)\n
	```
\\n- **Lightweight agentic tasks and data extraction**: Entity extraction,\\nclassification, and lightweight data processing pipelines supported with\\nstructured JSON output. For example, extracting structured data from an\\ne-commerce customer review:
	\\n
	```
	from pydantic import BaseModel, Field\n\nprompt = \"Analyze the user review and determine the aspect, sentiment score, summary quote, and return risk\"\ninput_text = \"The boots look amazing and the leather is high quality, but they run way too small. I'm sending them back.\"\n\nclass ReviewAnalysis(BaseModel):\n    aspect: str = Field(description=\"The feature mentioned (e.g., Price, Comfort, Style, Shipping)\")\n    summary_quote: str = Field(description=\"The specific phrase from the review about this aspect\")\n    sentiment_score: int = Field(description=\"1 to 5 (1=worst, 5=best)\")\n    is_return_risk: bool = Field(description=\"True if the user mentions returning the item\")\n\nresponse = client.models.generate_content(\n    model=\"gemini-3.1-flash-lite-preview\",\n    contents=[prompt, input_text],\n    config={\n        \"response_mime_type\": \"application/json\",\n        \"response_json_schema\": ReviewAnalysis.model_json_schema(),\n    },\n)\n\nprint(response.text)\n
	```
\\n- **Document processing and summarization**: Parse PDFs and return concise\\nsummaries, like for building a document processing pipeline or quickly\\ntriaging incoming files:
	\\n
	```
	import httpx\n\n# Download a sample PDF document\ndoc_url = \"https://storage.googleapis.com/generativeai-downloads/data/med_gemini.pdf\"\ndoc_data = httpx.get(doc_url).content\n\nprompt = \"Summarize this document\"\nresponse = client.models.generate_content(\n    model=\"gemini-3.1-flash-lite-preview\",\n    contents=[\n        types.Part.from_bytes(\n            data=doc_data,\n            mime_type='application/pdf',\n        ),\n        prompt\n    ]\n)\n\nprint(response.text)\n
	```
\\n- **Model routing**: Use a low-latency and low-cost model as a classifier that\\nroutes queries to the appropriate model based on task complexity. This is a\\nreal pattern in production — the open-source [Gemini CLI](\"https://geminicli.com/docs/core/#model-fallback\") uses Flash-Lite to\\nclassify task complexity and route to Flash or Pro accordingly.
	\\n
	```
	FLASH_MODEL = 'flash'\nPRO_MODEL = 'pro'\n\nCLASSIFIER_SYSTEM_PROMPT = f\"\"\"\nYou are a specialized Task Routing AI. Your sole function is to analyze the user's request and classify its complexity. Choose between \`{FLASH_MODEL}\` (SIMPLE) or \`{PRO_MODEL}\` (COMPLEX).\n1.  \`{FLASH_MODEL}\`: A fast, efficient model for simple, well-defined tasks.\n2.  \`{PRO_MODEL}\`: A powerful, advanced model for complex, open-ended, or multi-step tasks.\n\nA task is COMPLEX if it meets ONE OR MORE of the following criteria:\n1.  High Operational Complexity (Est. 4+ Steps/Tool Calls)\n2.  Strategic Planning and Conceptual Design\n3.  High Ambiguity or Large Scope\n4.  Deep Debugging and Root Cause Analysis\n\nA task is SIMPLE if it is highly specific, bounded, and has Low Operational Complexity (Est. 1-3 tool calls).\n\"\"\"\n\nuser_input = \"I'm getting an error 'Cannot read property 'map' of undefined' when I click the save button. Can you fix it?\"\n\nresponse_schema = {\n  \"type\": \"object\",\n  \"properties\": {\n    \"reasoning\": {\n      \"type\": \"string\",\n      \"description\": \"A brief, step-by-step explanation for the model choice, referencing the rubric.\"\n    },\n    \"model_choice\": {\n      \"type\": \"string\",\n      \"enum\": [FLASH_MODEL, PRO_MODEL]\n    }\n  },\n  \"required\": [\"reasoning\", \"model_choice\"]\n}\n\nresponse = client.models.generate_content(\n    model=\"gemini-3.1-flash-lite-preview\",\n    contents=user_input,\n    config={\n        \"system_instruction\": CLASSIFIER_SYSTEM_PROMPT,\n        \"response_mime_type\": \"application/json\",\n        \"response_json_schema\": response_schema\n    },\n)\n\nprint(response.text)\n
	```
\\n- **Thinking**: For better accuracy for tasks that benefit from step-by-step\\nreasoning, configure thinking so the model spends additional compute on\\ninternal reasoning before producing the final output:
	\\n
	```
	response = client.models.generate_content(\n    model=\"gemini-3.1-flash-lite-preview\",\n    contents=\"How does AI work?\",\n    config=types.GenerateContentConfig(\n        thinking_config=types.ThinkingConfig(thinking_level=\"high\")\n    ),\n)\n\nprint(response.text)\n
	```
\\n
\\n\\n \\n\\n \\n

\\n\\n \\n \\n \\n \\n

Was this helpful?

\\n \\n \\n \\n\\n  \\n\\n \\n \\n \\n \\n\\n

\\n\\n\\n\\n

Except as otherwise noted, the content of this page is licensed under the [Creative Commons Attribution 4.0 License](\"https://creativecommons.org/licenses/by/4.0/\"), and code samples are licensed under the [Apache 2.0 License](\"https://www.apache.org/licenses/LICENSE-2.0\"). For details, see the [Google Developers Site Policies](\"https://developers.google.com/site-policies\"). Java is a registered trademark of Oracle and/or its affiliates.

\\n

Last updated 2026-03-03 UTC.

\\n\\n\\n\\n\\n\\n\\n\\n \\n

\\n \\n \\n \\n \\n \\n \\n \\n \\n

\\n \\n \\n

","

\\n \\n \\n \\n

\\n

\\

---
*Clipped: March 11, 2026*