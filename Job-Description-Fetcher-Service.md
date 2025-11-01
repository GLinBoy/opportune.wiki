## Overview

The Job Description Fetcher Service is a modular service designed to fetch and parse job descriptions from various job posting websites. It uses a strategy pattern to support multiple sources (LinkedIn, Indeed, and a default fallback).

## Architecture

### Components

1. **JobDescriptionFetcherService** - Main service interface
2. **JobDescriptionParserStrategy** - Strategy interface for implementing different parsers
3. **JobDescriptionContentDTO** - Data transfer object for fetched content

### Strategy Implementations

- **DefaultJobDescriptionParserStrategy** - Fallback parser for any URL
- **LinkedInJobDescriptionParserStrategy** - LinkedIn-specific parser (extensible)
- **IndeedJobDescriptionParserStrategy** - Indeed-specific parser (extensible)

## Usage

### Basic Usage

```kotlin
@Autowired
private lateinit var jobDescriptionFetcherService: JobDescriptionFetcherService

fun fetchJob() {
    val result = jobDescriptionFetcherService.fetchJobDescription("https://example.com/job")

    println("Source Type: ${result.sourceType}")
    println("Status Code: ${result.statusCode}")
    println("Content: ${result.content}")
}
```

### Strategy Selection

The service automatically selects the appropriate strategy based on the URL:

- URLs containing `linkedin.com/jobs/view/` → LinkedIn strategy
- URLs containing `indeed.com/viewjob` → Indeed strategy
- All other URLs → Default strategy

## Extension Guide

### Adding a New Job Source

To add support for a new job posting website:

1. Create a new strategy class implementing `JobDescriptionParserStrategy`
2. Add `@Component` annotation
3. Use `@Order` to set priority (lower number = higher priority)
4. Implement the three required methods:
   - `canHandle(url: String): Boolean` - Determine if this strategy can handle the URL
   - `fetchContent(url: String): JobDescriptionContentDTO` - Fetch and parse content
   - `getSourceType(): String` - Return a unique identifier

Example:

```kotlin
@Component
@Order(3)
class GlassdoorJobDescriptionParserStrategy(
    private val defaultStrategy: DefaultJobDescriptionParserStrategy
) : JobDescriptionParserStrategy {

    companion object {
        private const val SOURCE_TYPE = "glassdoor"
        private val PATTERNS = listOf(
            Regex("glassdoor\\.com/job-listing/.*", RegexOption.IGNORE_CASE)
        )
    }

    override fun canHandle(url: String): Boolean {
        return PATTERNS.any { it.containsMatchIn(url) }
    }

    override fun fetchContent(url: String): JobDescriptionContentDTO {
        // Implement custom fetching logic here
        val result = defaultStrategy.fetchContent(url)
        return result.copy(sourceType = SOURCE_TYPE)
    }

    override fun getSourceType(): String = SOURCE_TYPE
}
```

### Enhancing Existing Strategies

The LinkedIn and Indeed strategies currently delegate to the default parser. To enhance them:

1. Add custom HTTP headers or authentication
2. Parse the HTML DOM to extract specific job details
3. Handle pagination or API calls
4. Add error handling for source-specific issues

Example enhancement:

```kotlin
override fun fetchContent(url: String): JobDescriptionContentDTO {
    log.debug("Fetching LinkedIn job posting from URL: {}", url)

    // Custom HTTP client configuration for LinkedIn
    val request = HttpRequest.newBuilder()
        .uri(URI.create(url))
        .header("User-Agent", "Custom LinkedIn Bot")
        .header("X-LI-Identity", getLinkedInToken()) // Add authentication
        .GET()
        .build()

    val response = httpClient.send(request, HttpResponse.BodyHandlers.ofString())

    // Parse LinkedIn-specific content
    val parsedContent = parseLinkedInHtml(response.body())

    return JobDescriptionContentDTO(
        content = parsedContent,
        url = url,
        sourceType = SOURCE_TYPE,
        statusCode = response.statusCode(),
        contentType = response.headers().firstValue("Content-Type").orElse(null)
    )
}
```

### Configuration

The default parser uses the following settings:

- Connect timeout: 10 seconds
- Read timeout: 30 seconds
- User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
- Follow redirects: Enabled
- Title extraction: Automatically extracts page title from `<title>` HTML tag

These can be customized by modifying the `DefaultJobDescriptionParserStrategy` class.

## Error Handling

The service throws exceptions in the following cases:

- `IllegalArgumentException` - When URL is blank or invalid
- `IllegalStateException` - When no strategy can handle the URL
- `RuntimeException` - When fetching or parsing fails

Always wrap calls in try-catch blocks:

```kotlin
try {
    val result = jobDescriptionFetcherService.fetchJobDescription(url)
    // Process result
} catch (e: IllegalArgumentException) {
    // Handle invalid URL
} catch (e: RuntimeException) {
    // Handle fetch/parse errors
}
```

## Testing

The service includes unit tests in `JobDescriptionFetcherServiceTest.kt`. Run tests with:

```bash
./gradlew test --tests JobDescriptionFetcherServiceTest
```

## Future Enhancements

- Add caching to avoid refetching the same URLs
- Implement rate limiting per source
- Add support for authenticated sources (API keys, OAuth)
- Parse structured data from HTML (job title, company, salary, etc.)
- Add retry logic with exponential backoff
- Support for headless browser for JavaScript-heavy sites

