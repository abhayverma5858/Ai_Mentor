# Existing LLM Usage Analysis

## 1. Current AI Providers

AI Mentor currently uses two main LLM providers:

- **Gemini:** Primary AI provider used for most AI workflows.
- **Groq:** Backup provider used when Gemini fails.
- **Embeddings:** Uses a separate Gemini embedding provider.

## 2. AI Workflows and Provider Usage

The application uses Gemini and Groq for different AI-powered features.

| AI Workflow | Current Provider | Implementation |
|---|---|---|
| Lesson Script | Gemini → Groq | Provider abstraction |
| Syllabus | Gemini → Groq | Provider abstraction |
| Quiz | Gemini → Groq | Direct helper functions |
| Flashcards | Gemini → Groq | Direct helper functions |
| Summary | Gemini → Groq | Direct helper functions |
| Code Explanation | Gemini → Groq | Provider abstraction |
| AI Assistant | Gemini | Direct Gemini integration |
| Embeddings | Gemini | Separate embedding provider |

## 3. Important Code Files

The following files handle the existing AI provider implementation:

| File | Responsibility |
|---|---|
| `providers/manager.py` | Provider selection and fallback handling |
| `providers/base.py` | Common provider interface and generation methods |
| `providers/gemini_provider.py` | Gemini API integration |
| `providers/groq_provider.py` | Groq API integration |
| `providers/validation.py` | Output validation and sanitization |
| `providers/embedding_provider.py` | Embedding generation |
| `assistant_service.py` | AI assistant response generation |
| `config.py` | API keys, model names and timeout settings |
| `lesson_pipeline.py` | Lesson generation pipeline |

## 4. Provider Selection and Fallback Mechanism

AI Mentor uses Gemini as the primary provider and Groq as a fallback provider.

- The provider manager first attempts generation using Gemini.
- If Gemini fails, it attempts generation using Groq for supported workflows.
- Both providers have separate API integration implementations.
- Lesson script, syllabus and code explanation use the common provider abstraction.
- Quiz, flashcards and summary use direct Gemini and Groq helper functions.

## 5. Important Observations

- Gemini API key is currently mandatory in the AI service configuration.
- Groq is optional and enabled when its API key is configured.
- The AI assistant directly uses Gemini chat integration.
- Quiz, flashcards and summary do not currently follow the same provider abstraction as lesson script and syllabus.
- Lesson generation records provider name, model name and generation duration.
- Lesson generation also involves TTS, avatar processing, FFmpeg and video uploading. Therefore, LLM generation time should be measured separately from the complete video generation time.

## 6. Limitations of Current Implementation

- The AI assistant is directly dependent on Gemini.
- Some workflows use direct provider helper functions instead of a common provider interface.
- Gemini API key is mandatory for service configuration.
- Different workflows have different timeout requirements.
- Current lesson script validation mainly checks and sanitizes the generated text. It does not fully evaluate educational correctness or answer quality.
- A new lightweight provider may require changes in multiple parts of the existing implementation.

## 7. Embedding Architecture

AI Mentor uses a separate embedding provider interface.

- Embeddings are handled independently from chat and text-generation providers.
- The current embedding implementation uses Gemini.
- Embedding vectors are normalized and validated.
- Different embedding models can produce incompatible vector representations.
- Therefore, embeddings should remain unchanged during the initial lightweight LLM prototype.

## 8. Initial Research Conclusion

The existing architecture already supports Gemini and Groq for several AI workflows. However, some workflows use direct provider integrations, while others use the common provider abstraction.

Before integrating a lightweight open-source model, its performance, output quality, memory requirements, response time and compatibility with existing workflows must be evaluated.

No production-level provider replacement should be made before completing the comparative evaluation and receiving approval.

## 9. Timeout Configuration

Different AI workflows have different timeout settings.

| Workflow | Timeout |
|---|---:|
| AI Assistant | 20 seconds |
| Code Explanation | 60 seconds |
| Syllabus Generation | 15 seconds |
| Summary Generation | 30 seconds |
| AI Service LLM | 60 seconds (default) |

These values are configured at different application layers. Actual runtime values may vary depending on environment configuration.
