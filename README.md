# 🎨 Ghibli Art AI - AI-Powered Anime Art Generation API

## Overview

A Spring Boot REST API that generates anime-style artwork from text prompts or uploaded images using Stability AI. It also integrates with Groq for prompt enhancement and provides heuristic, local image emotion analysis. The API is the backend service for a separate React/Vite frontend. Generated images are returned as PNG bytes; this backend does not persist them.

---
## 📋 Table of Contents

- [Overview](#overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [Configuration](#-configuration)
- [API Endpoints](#-api-endpoints)
- [Usage Examples](#-usage-examples)
- [Project Structure](#-project-structure)
- [Key Implementation Details](#-key-implementation-details)
- [Error Handling](#-error-handling)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)
- [Support & Contact](#-support--contact)
- [Acknowledgments](#-acknowledgments)
- [Project Statistics](#-project-statistics)
- [Interview Talking Points](#-interview-talking-points)

---
## ✨ Features

- **Text-to-Image Generation**: Convert text descriptions into stunning anime artwork
- **Image-to-Image Style Transfer**: Transform existing images with Ghibli-style anime aesthetic
- **Automatic Image Resizing**: Handles image optimization for API compatibility
- **AI Prompt Enhancement**: Uses Groq chat completions to expand a short prompt; falls back to the original prompt when enhancement fails
- **Image Emotion Analysis**: Computes color/brightness-based emotion insights locally; this is heuristic image analysis, not a vision-model inference
- **REST API**: HTTP endpoints for generation, prompt enhancement, and analysis
- **CORS Support**: Cross-origin requests enabled for frontend integration
- **Spring Cloud OpenFeign Integration**: Declarative HTTP client for seamless API communication
- **Error Handling**: Controllers validate some inputs and return HTTP status codes; failures currently return empty response bodies, while prompt enhancement falls back to the original prompt
- **API Documentation**: Built-in Swagger UI for interactive API exploration
- **Java 17 / Spring Boot 3.5.0**: Maven-based backend project; production readiness depends on deployment configuration, security, observability, and testing beyond this repository setup

---

## 🏗️ Architecture

The React/Vite UI communicates with the Spring Boot REST API. All requests enter through a controller and its corresponding service, then follow one of the three feature paths below. Each feature result returns through its service and controller to the UI.

```
┌───────────────────────────────────┐
│ UI: React + Vite Frontend         │
└─────────────────┬─────────────────┘
      │ HTTP request (JSON / multipart/form-data)
      ▼
┌───────────────────────────────────┐
│ REST Controller Layer (/api/v1)   │
│ GenerationController              │
│ PromptEnhancerController          │
│ EmotionalAnalysisController       │
└─────────────────┬─────────────────┘
      │ Routes request
      ▼
┌───────────────────────────────────┐
│ Service Layer                     │
│ GhibliArtService                  │
│ PromptEnhancerService             │
│ EmotionalAnalysisService          │
└─────────────────┬─────────────────┘
      │
       ┌──────────┼───────────┐
       ▼          ▼           ▼
┌──────────────┐ ┌──────────────┐ ┌─────────────────────┐
│ Generation   │ │ Prompt       │ │ Emotion analysis   │
│ flow         │ │ enhancement  │ │ flow (local)        │
└──────────────┘ └──────────────┘ └─────────────────────┘

GENERATION FLOW
┌─────────────────┐   text / processed image   ┌─────────────────┐
│ GhibliArtService│────────────────────────────▶│StabiltyAIClient │
└───────┬─────────┘                             │   (OpenFeign)   │
  │ image upload only                     └────────┬────────┘
  ▼                                                │ HTTP request
┌─────────────────┐                                      ▼
│ImageResizingUtil│                             ┌─────────────────┐
│ resize + JPEG   │                             │ Stability AI API│
└───────┬─────────┘                             └────────┬────────┘
  └──────── processed image ──────────────────────▶│
                   PNG response
┌─────────────────┐◀──────────── PNG bytes ─────────────┘
│ GhibliArtService│──▶ GenerationController ──▶ UI
└─────────────────┘

PROMPT ENHANCEMENT FLOW
┌────────────────────┐  ┌─────────────────┐  ┌──────────────┐
│PromptEnhancerService│─▶│ GroqClient      │─▶│ Groq API     │
└──────────▲─────────┘  │ (OpenFeign)     │  └──────┬───────┘
     └── enhanced prompt or original prompt ◀──┘
         fallback on provider failure
         │
         └──▶ PromptEnhancerController ──▶ UI

EMOTION ANALYSIS FLOW (NO EXTERNAL API)
┌──────────────────────────┐  ┌──────────────────────┐
│EmotionalAnalysisService  │─▶│EmotionalAnalyzerUtil │
└────────────▲─────────────┘  └──────────┬───────────┘
       └── emotion result (JSON) ◀─┘
      │
      └──▶ EmotionalAnalysisController ──▶ UI
```

Generation returns PNG bytes; prompt enhancement and emotion analysis return JSON. Emotion analysis is entirely local. Prompt fallback is implemented by `PromptEnhancerService`, not by the Feign client.

### Architecture flow

1. **UI → API:** The frontend sends JSON for text generation and prompt enhancement, or `multipart/form-data` for image-to-image generation and emotion analysis.
2. **API → controller:** Spring routes the request to `GenerationController`, `PromptEnhancerController`, or `EmotionalAnalysisController` according to its `/api/v1` endpoint.
3. **Controller → service:** The selected controller passes request data to its corresponding service. Controllers own HTTP mapping and response formatting; services coordinate the feature work.
4. **Generation → Stability AI:** Text-to-image requests go from `GhibliArtService` through `StabiltyAIClient` to Stability AI. Image-to-image requests first pass through `ImageResizingUtil` for resizing and JPEG re-encoding, then use the same client. Stability AI returns PNG bytes.
5. **Prompt enhancement → Groq:** `PromptEnhancerService` sends the prompt and style through `GroqClient` to Groq. The service returns Groq's enhanced text, or falls back to the original prompt if the provider call fails.
6. **Emotion analysis stays local:** `EmotionalAnalysisService` passes image bytes to `EmotionalAnalyzerUtil`. That utility computes color/brightness-based emotion scores and insights without calling Groq or Stability AI.
7. **Result → UI:** Results flow back through the service and controller to the frontend. Generation endpoints return PNG bytes; prompt-enhancement and emotion-analysis endpoints return JSON.

### Why this flow fits the implementation

- **The UI is shown separately** because React/Vite is a separate frontend application communicating with the backend over HTTP.
- **Controllers are separated from services** so HTTP request/response concerns are not mixed with feature orchestration.
- **Provider clients are only used for external calls:** `StabiltyAIClient` calls Stability AI, and `GroqClient` calls Groq. Emotion analysis is a local utility path, so it correctly bypasses both provider clients.
- **Image resizing is conditional:** only image-to-image uploads use `ImageResizingUtil`; text-to-image requests go directly from `GhibliArtService` to the Stability AI client.
- **There is no database layer:** this backend does not persist requests, prompts, or generated images.

### Architecture and design practices

1. **Layered design:** Controllers handle HTTP mapping, services coordinate feature logic, and Feign clients encapsulate outbound provider calls.
2. **Dependency injection:** Spring manages the controller, service, and client dependencies.
3. **External service integration:** OpenFeign is used for Stability AI and Groq communication.
4. **Prompt construction:** Services add style context and build provider requests; these are implementation behaviors, not separate Decorator/Strategy pattern abstractions.

---

## 🛠️ Tech Stack

| Component | Version | Purpose |
|-----------|---------|---------|
| **Java** | 17 | Base programming language |
| **Spring Boot** | 3.5.0 | Application framework |
| **Spring Cloud OpenFeign** | 2025.0.0 | Declarative HTTP client |
| **Spring Web** | 3.5.0 | REST controller support |
| **SpringDoc OpenAPI** | 2.5.0 | API documentation & Swagger UI |
| **Project Lombok** | 1.18.38 | Boilerplate code reduction |
| **Maven** | 3.x+ | Build and dependency management |
| **Embedded servlet container** | Spring Boot managed | Serves the Spring MVC application |

---

## 📋 Prerequisites

- **Java Development Kit (JDK)**: Version 17 or higher
- **Maven**: Version 3.6.0 or higher, or use the included Maven Wrapper via `sh ./mvnw` (the checked-in wrapper is not executable)
- **Git**: For version control
- **Stability AI API Key**: Obtain from [stability.ai](https://stability.ai)
- **Internet Connection**: For API communication

### Optional:
- **Postman/Insomnia**: For API testing
- **VS Code / IntelliJ IDEA**: IDE for development

---

## 📦 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/RajendraPatil98/Ghibli-Backend.git
cd Ghibli-Backend
```

### Step 2: Verify Java Installation

```bash
java -version
# Output should show Java 17 or higher
```

### Step 3: Configure Environment Variables

The application reads the secrets from environment variables. Set them in your shell or deployment environment; do not commit real API keys. For macOS/Linux:

```bash
export STABILITY_API_KEY="your_stability_ai_api_key"
export GROQ_API_KEY="your_groq_api_key"
```

The checked-in `application.properties` maps these environment variables to Spring properties. Its relevant configuration is:

```properties
stability.api.key=${STABILITY_API_KEY}
stability.api.base-url=https://api.stability.ai
groq.api.key=${GROQ_API_KEY}
groq.api.base-url=https://api.groq.com/openai/v1
server.port=8082
```

Set both keys before running the build/tests or starting the application because Spring resolves them during application-context startup.

Multipart uploads are limited by the current Spring configuration to 20 MB per file and 20 MB per request.

### Step 4: Build the Project

```bash
# Using the included Maven Wrapper
sh ./mvnw clean install

# Or use an installed Maven
mvn clean install
```

### Step 5: Run the Application

```bash
# Using the Maven Wrapper
sh ./mvnw spring-boot:run

# Or using installed Maven
mvn spring-boot:run

# Or run the packaged application after building
java -jar target/ghibliapi-0.0.1-SNAPSHOT.jar
```

### Step 6: Verify Application Startup

When startup completes, the API listens on `http://localhost:8082`. Open `http://localhost:8082/swagger-ui/index.html` to view the generated API documentation.

---

## ⚙️ Configuration

### API keys

1. Create a Stability AI key from the [Stability AI Platform](https://platform.stability.ai/account/keys).
2. Create a Groq API key from the [Groq Console](https://console.groq.com/keys).
3. Set `STABILITY_API_KEY` and `GROQ_API_KEY` in your local shell or deployment environment. Do not put live keys in source control.

```properties
stability.api.key=${STABILITY_API_KEY}
groq.api.key=${GROQ_API_KEY}
```

The Groq enhancement service has a fallback to the original prompt if the Groq call fails. The application configuration still resolves the `GROQ_API_KEY` property at startup, so configure it unless the application configuration is changed to make that property optional.

### Deployment configuration notes

- The Dockerfile, Docker Compose file, and Render manifest currently use `/actuator/health` as a health check, but this project does not include Spring Boot Actuator. Those checks will fail unless Actuator is added or the health-check path is changed to an implemented endpoint.
- The Render manifest currently marks the provider keys as build-scoped, while the running Spring Boot application needs them at runtime. Ensure both secrets are available to the running service in Render's environment configuration.
- Do not publish or commit real provider API keys.

### CORS Configuration

The controllers currently allow the Vite development origins `http://localhost:5173` and `http://127.0.0.1:5173`, plus the Render origin configured in their `@CrossOrigin` annotations. Verify/update that deployed origin if the frontend hostname changes. For example, the generation controller currently contains:

```java
@CrossOrigin(origins = {
    "http://localhost:5173",      // Vite default port
    "http://127.0.0.1:5173",       // Localhost alternative
    "https://ghibli-frontend-for-stability-ghibli.onrender.com" // configured deployment origin
})
```

Each controller has its own `@CrossOrigin` annotation. Update the annotations consistently when changing allowed frontend origins; these annotations are not a centralized CORS policy.

### Server Port Configuration

```properties
# Default port: 8082
server.port=8082
```

---

## 🔌 API Endpoints

### 1. Text-to-Image Generation

**Endpoint**: `POST /api/v1/generate-from-text`

**Description**: Generates anime artwork from text description

**Request Body**:
```json
{
  "prompt": "A mystical forest with glowing trees",
  "style": "anime"
}
```

**Available Styles**:
- Frontend presets currently include `anime`, `digital-art`, `analog-film`, `cinematic`, and `comic-book`.
- The backend maps `general` to `anime` and converts underscores in a supplied style to hyphens before forwarding it to Stability AI. Preset validation is delegated to the external provider.

**Response**:
- **Success (200)**: Binary PNG image data (`Content-Type: image/png`)
- **Error (400)**: Malformed JSON or request-binding failure
- **Error (500)**: Generation/provider exceptions are caught by the controller and returned with an empty body; required fields are not comprehensively validated in the controller

**Example using cURL**:
```bash
curl -X POST http://localhost:8082/api/v1/generate-from-text \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A beautiful castle in the clouds",
    "style": "anime"
  }' \
  --output generated_image.png
```

### 2. Image-to-Image Style Transfer

**Endpoint**: `POST /api/v1/generate`

**Description**: Transforms an existing image with Ghibli-style anime aesthetic

**Request Parameters**:
- `image` (multipart/form-data, required): An image file decodable by Java ImageIO (for example, PNG or JPEG)
- `prompt` (string, required): Additional description to guide the transformation

**Response**:
- **Success (200)**: Binary PNG image data
- **Error (400)**: Bad request (missing image)
- **Error (500)**: Server error

**Example using cURL**:
```bash
curl -X POST http://localhost:8082/api/v1/generate \
  -F "image=@path/to/image.jpg" \
  -F "prompt=Transform this into beautiful anime art" \
  --output transformed_image.png
```

**Example using JavaScript Fetch API**:
```javascript
const formData = new FormData();
formData.append('image', fileInput.files[0]);
formData.append('prompt', 'Beautiful anime transformation');

const response = await fetch('http://localhost:8082/api/v1/generate', {
  method: 'POST',
  body: formData
});

const imageBlob = await response.blob();
const imageUrl = URL.createObjectURL(imageBlob);
```

### 3. Prompt Enhancement

**Endpoint**: `POST /api/v1/enhance-prompt`

**Description**: Requests a more descriptive image-generation prompt from Groq. If the Groq call fails, the service returns the original prompt in the response.

**Request Body**:
```json
{
  "prompt": "A small house beside a river",
  "style": "anime"
}
```

**Response**: JSON containing the enhanced prompt (or original prompt fallback). An empty/missing prompt returns `400`; an unhandled controller error returns `500` with an empty body.

The JSON response field is `enhanced_prompt`.

### 4. Image Emotion Analysis

**Endpoint**: `POST /api/v1/analyze-emotion`

**Description**: Analyzes uploaded image colors and visual measurements locally to estimate emotion scores. This is heuristic analysis, not an external AI vision service.

**Request**: `multipart/form-data` with required `image` file.

**Success response**: JSON with `emotions`, `dominant_emotion`, `key_elements`, and `suggestions`. Missing/empty images return `400`; processing errors return `500` with an empty body.

**Example using cURL**:
```bash
curl -X POST http://localhost:8082/api/v1/analyze-emotion \
  -F "image=@generated_image.png"
```

### 5. API Documentation

**Endpoint**: `GET /swagger-ui/index.html` (SpringDoc Swagger UI; `/swagger-ui.html` may redirect depending on configuration)

Interactive API documentation powered by Swagger UI. View all endpoints, try them out, and see real-time responses.

---

## 💡 Usage Examples

### Example 1: Generate Anime Art from Text (Python)

```python
import requests
import json

url = "http://localhost:8082/api/v1/generate-from-text"

payload = {
    "prompt": "A girl with long hair standing on a cliff overlooking mountains",
    "style": "anime"
}

headers = {
    "Content-Type": "application/json"
}

response = requests.post(url, json=payload, headers=headers)

if response.status_code == 200:
    with open("output.png", "wb") as f:
        f.write(response.content)
    print("Image generated successfully!")
else:
    print(f"Error: {response.status_code}")
    print(response.text)
```

### Example 2: Transform Image with Ghibli Style (JavaScript/React)

```javascript
import React, { useState } from 'react';

function GhibliArtGenerator() {
  const [image, setImage] = useState(null);
  const [prompt, setPrompt] = useState('');
  const [loading, setLoading] = useState(false);
  const [generatedImage, setGeneratedImage] = useState(null);

  const handleGenerateArt = async () => {
    if (!image || !prompt) {
      alert('Please provide both image and prompt');
      return;
    }

    setLoading(true);
    const formData = new FormData();
    formData.append('image', image);
    formData.append('prompt', prompt);

    try {
      const response = await fetch('http://localhost:8082/api/v1/generate', {
        method: 'POST',
        body: formData
      });

      if (response.ok) {
        const blob = await response.blob();
        setGeneratedImage(URL.createObjectURL(blob));
      } else {
        alert('Failed to generate art');
      }
    } catch (error) {
      console.error('Error:', error);
      alert('Error generating art');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      <input
        type="file"
        accept="image/*"
        onChange={(e) => setImage(e.target.files[0])}
      />
      <textarea
        value={prompt}
        onChange={(e) => setPrompt(e.target.value)}
        placeholder="Describe the transformation..."
      />
      <button onClick={handleGenerateArt} disabled={loading}>
        {loading ? 'Generating...' : 'Generate Ghibli Art'}
      </button>
      {generatedImage && <img src={generatedImage} alt="Generated" />}
    </div>
  );
}

export default GhibliArtGenerator;
```

### Example 3: Sequential Generation Requests (Node.js)

The API does not expose a batch endpoint; this client example sends multiple independent requests in sequence.

```javascript
const axios = require('axios');
const fs = require('fs');

async function generateBatchArt() {
  const prompts = [
    "A magical forest with glowing flowers",
    "An ancient temple in the mountains",
    "A girl flying through clouds"
  ];

  for (let i = 0; i < prompts.length; i++) {
    try {
      const response = await axios.post(
        'http://localhost:8082/api/v1/generate-from-text',
        {
          prompt: prompts[i],
          style: "anime"
        },
        { responseType: 'arraybuffer' }
      );

      fs.writeFileSync(`output_${i + 1}.png`, response.data);
      console.log(`Generated image ${i + 1} successfully`);
    } catch (error) {
      console.error(`Error generating image ${i + 1}:`, error.message);
    }
  }
}

generateBatchArt();
```

---

## 📁 Project Structure

```
ghibliapi/
├── src/
│   ├── main/
│   │   ├── java/in/rajendrapatil/ghibliapi/
│   │   │   ├── GhibliapiApplication.java          # Spring Boot entry point
│   │   │   ├── controller/
│   │   │   │   ├── GenerationController.java      # Image generation endpoints
│   │   │   │   ├── PromptEnhancerController.java   # Prompt enhancement endpoint
│   │   │   │   └── EmotionalAnalysisController.java # Local image analysis endpoint
│   │   │   ├── service/
│   │   │   │   ├── GhibliArtService.java          # Image generation orchestration
│   │   │   │   ├── PromptEnhancerService.java     # Groq prompt enhancement
│   │   │   │   └── EmotionalAnalysisService.java  # Emotion analysis orchestration
│   │   │   ├── client/
│   │   │   │   ├── StabiltyAIClient.java          # Stability AI Feign client
│   │   │   │   └── GroqClient.java                # Groq Feign client
│   │   │   ├── config/
│   │   │   │   └── FeignConfig.java               # Feign configuration
│   │   │   ├── dto/                               # API and provider request/response models
│   │   │   └── util/                              # Image resizing and emotion analysis helpers
│   │   └── resources/
│   │       └── application.properties             # Configuration file
│   └── test/
│       └── java/in/rajendrapatil/ghibliapi/
│           └── GhibliapiApplicationTests.java      # Application context-load test
├── pom.xml                                         # Maven configuration
├── mvnw                                            # Maven Wrapper (Unix)
└── README.md                                       # This file

```

---

## 🔍 Key Implementation Details

### 1. **Spring Cloud OpenFeign Integration**

The `StabiltyAIClient` interface uses declarative HTTP client capabilities:

```java
@FeignClient(
    name = "stabilityAiClient",
    url = "${stability.api.base-url}",
    configuration = FeignConfig.class
)
public interface StabiltyAIClient {
    // Declarative method signatures
}
```

**Benefits**:
- Reduces boilerplate HTTP code
- Automatic serialization/deserialization
- Built-in error handling
- Spring integration

### 2. **Feign Configuration for Multipart Form Data**

The `FeignConfig.java` registers a Spring Form encoder for multipart provider requests. The current implementation is:

```java
@Bean
public Encoder feignFormEncoder() {
  return new SpringFormEncoder(
    new SpringEncoder(() -> new HttpMessageConverters(new RestTemplate().getMessageConverters()))
  );
}
```

**Purpose**: Enables file upload capability in Feign clients

### 3. **Image Resizing Utility**

Handles automatic image optimization to meet API requirements:

```
Original Image → Validation → Resizing (if needed) → API Call
```

**Features**:
- Selects the closest supported Stability AI dimension and pads the resized image to preserve its aspect ratio.
- Re-encodes uploaded images as JPEG at a fixed compression quality, including images that already have a supported dimension.
- Decodes image formats supported by Java ImageIO; the forwarded image is JPEG.
- The utility comments describe a 5 MB target, but the code does not enforce a maximum output size.

### 4. **Prompt Engineering Strategy**

Adds contextual styling to user prompts:

```java
// User prompt: "A magical forest"
// Final prompt: "A magical forest, in the beautiful, detailed anime style of studio ghibli."
String finalPrompt = prompt + ", in the beautiful, detailed anime style of studio ghibli.";
```

**Rationale**: Ensures consistent Ghibli aesthetic across generations

### 5. **Request-Response Transformation**

**TextToImageRequest Structure**:
```json
{
  "text_prompts": [
    { "text": "prompt text" }
  ],
  "cfg_scale": 7,
  "height": 1024,
  "width": 1024,
  "samples": 1,
  "steps": 30,
  "style_preset": "anime"
}
```

Maps user-friendly requests to Stability AI API format.

---

## ⚠️ Error Handling

### Common Error Scenarios

| Error | Cause | Solution |
|-------|-------|----------|
| `400 Bad Request` | Empty upload for image generation/emotion analysis, blank prompt for enhancement, or request binding failure | Check required multipart fields and JSON syntax |
| Upstream `401 Unauthorized` | Invalid/missing provider API key | Check `STABILITY_API_KEY` or `GROQ_API_KEY`; provider exceptions may be mapped to backend `500` responses |
| Upstream validation error (for example, blank generation prompt) | Invalid generation input or unsupported preset | Send a non-empty prompt and supported style; text-generation inputs are not fully validated in the controller |
| `500 Internal Server Error` | Provider, processing, or other server-side exception | Check application output and provider status; current controller error bodies are empty |
| Connection failure | Cannot reach Stability AI or Groq | Verify internet access, provider availability, and configured API base URL |

### Error Response Format

For handled `500` errors, the controllers return an empty response body. There is no shared structured error-response contract yet; adding one is a future improvement.

### Debugging Tips

1. **Enable Debug Logging**:
```properties
logging.level.in.rajendrapatil.ghibliapi=DEBUG
logging.level.org.springframework.cloud.openfeign=DEBUG
```

2. **Check Application Logs**: Spring Boot logs to the process console by default. If file logging is configured in your environment, you can follow that configured file, for example:
```bash
tail -f logs/application.log
```

3. **Verify API Keys**: Confirm `STABILITY_API_KEY` and `GROQ_API_KEY` are set in the process environment and check each provider's current console/documentation for account or key-status issues.

---

## 🚀 Future Enhancements

1. **Database Integration**
   - Store generation history
   - User account management
   - Generation statistics

2. **Advanced Features**
   - Multiple style presets (Miyazaki, Takahata, etc.)
   - Negative prompts for fine-grained control
   - Batch generation API
   - Real-time WebSocket updates for long-running generations

3. **Performance Optimization**
   - Request caching layer
   - Image compression
   - Asynchronous processing with message queues (RabbitMQ/Kafka)

4. **Monitoring & Analytics**
   - Integration with Prometheus/Grafana
   - Request rate limiting
   - API usage analytics dashboard

5. **Authentication & Security**
   - JWT-based authentication
   - API key management
   - Rate limiting per user
   - HTTPS/TLS enforcement

6. **Testing**
   - Comprehensive unit tests
   - Integration tests
   - Load testing with JMeter
   - Mock Stability AI client for offline testing

The current test source contains a Spring application-context load test only. The additional tests above are proposed improvements, not existing coverage.

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/your-feature`
3. **Make your changes**
4. **Write/update tests**
5. **Commit with clear messages**: `git commit -m "Add: your feature description"`
6. **Push to branch**: `git push origin feature/your-feature`
7. **Create a Pull Request**

---

## 📄 License

No `LICENSE` file is currently present in this backend project. The project license is therefore not specified here; add the license you intend to use before publishing a license claim.

---

## 📞 Support & Contact

- **Issues**: Report bugs via GitHub Issues
- **Documentation**: API docs are available at `/swagger-ui/index.html` (the `/swagger-ui.html` URL may redirect).

---

## 🙏 Acknowledgments

- **Stability AI**: For providing powerful image generation API
- **Studio Ghibli**: Inspiration for the artistic direction; this is an independent, unofficial project and is not affiliated with or endorsed by Studio Ghibli.
- **Spring Boot Community**: For excellent framework and documentation
- **OpenFeign**: For declarative HTTP client capabilities

---

## 📊 Project Statistics

- **Language**: Java 17
- **Framework**: Spring Boot 3.5.0
- **API Endpoints**: 4 application endpoints (+ OpenAPI/Swagger documentation)
- **External APIs**: 2 (Stability AI for image generation and Groq for prompt enhancement)
- **Persistence**: No database or persistent storage configured
- **Build Tool**: Maven

---

## 🎯 Interview Talking Points

### Technical Highlights:

1. **Layered backend architecture**: One Spring Boot API service separated into controller, service, and outbound-client layers.

2. **Spring Cloud Integration**: OpenFeign declarative clients for Stability AI and Groq; a custom Feign encoder is configured for multipart provider requests.

3. **API Integration**: Describe how multipart image input is resized/re-encoded before the Stability AI request, and how provider request/response payloads are mapped.

4. **Error handling and fallbacks**: Prompt enhancement falls back to the original prompt; controller-level `500` responses are currently empty. A structured error contract is a potential improvement.

5. **Configuration Management**: Externalized configuration using properties files for environment flexibility

6. **Stateless request processing**: Requests and generated images are handled in memory; no database or persistent storage is configured.

7. **HTTP API design**: Explain the endpoint mappings, JSON/multipart request formats, and PNG/JSON response types; note that structured error responses and complete input validation remain improvements.

8. **CORS configuration**: The controllers allow explicitly configured development and deployment origins; authentication and rate limiting are not currently implemented.

9. **API documentation**: OpenAPI/Swagger UI is available for exploring the endpoints.

### Problem-Solving Skills:

- Configured a custom OpenFeign encoder for multipart provider requests.
- Added image resizing and JPEG re-encoding for Stability AI image-to-image inputs.
- Added a Groq prompt-enhancement fallback that returns the original prompt when enhancement fails.

---

**Last Updated**: December 20, 2026

**Version**: 1.0.0

**Status**: Portfolio project. See the deployment notes above; the checked-in health checks and runtime secret configuration need attention before relying on the deployment setup.
























