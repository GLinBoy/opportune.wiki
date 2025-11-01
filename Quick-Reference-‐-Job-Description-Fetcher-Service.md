## 📦 Import the Service

```kotlin
import com.glinboy.opportune.service.JobDescriptionFetcherService
```

## 🔧 Inject the Service

```kotlin
@Service
class YourService(
    private val jobDescriptionFetcherService: JobDescriptionFetcherService
) {
    // Your code here
}
```

## 🚀 Use the Service

```kotlin
// Fetch any URL
val result = jobDescriptionFetcherService.fetchJobDescription("https://example.com/job")

// Access the results
println("Content: ${result.content}")
println("Source: ${result.sourceType}") // "default", "linkedin", or "indeed"
println("Status: ${result.statusCode}")
```

## 🎯 Supported URLs

| Platform | Example URL Pattern | Strategy Used |
|----------|-------------------|---------------|
| LinkedIn | `linkedin.com/jobs/view/123456` | `LinkedInJobDescriptionParserStrategy` |
| Indeed | `indeed.com/viewjob?jk=123456` | `IndeedJobDescriptionParserStrategy` |
| Others | Any valid URL | `DefaultJobDescriptionParserStrategy` |

## 🛠️ Add a New Source

```kotlin
@Component
@Order(3) // Lower number = higher priority
class YourSourceStrategy(
    private val defaultStrategy: DefaultJobDescriptionParserStrategy
) : JobDescriptionParserStrategy {

    override fun canHandle(url: String): Boolean {
        return url.contains("yoursite.com")
    }

    override fun fetchContent(url: String): JobDescriptionContentDTO {
        // Your custom logic here
        val result = defaultStrategy.fetchContent(url)
        return result.copy(sourceType = "yoursite")
    }

    override fun getSourceType(): String = "yoursite"
}
```

## 🔍 Error Handling

```kotlin
try {
    val result = jobDescriptionFetcherService.fetchJobDescription(url)
    // Process result
} catch (e: IllegalArgumentException) {
    // Invalid or blank URL
    log.error("Invalid URL: {}", url, e)
} catch (e: RuntimeException) {
    // Network error, timeout, or parsing error
    log.error("Failed to fetch: {}", url, e)
}
```

## 📊 Response Structure

```kotlin
data class JobDescriptionContentDTO(
    val content: String,        // Raw HTML or text
    val url: String,            // Original URL
    val sourceType: String,     // "default", "linkedin", "indeed"
    val statusCode: Int,        // HTTP status code (e.g., 200)
    val contentType: String?,   // MIME type (e.g., "text/html")
    val title: String?          // Page title extracted from <title> tag
)
```

## 🧪 Testing

```kotlin
@SpringBootTest
class MyServiceTest {

    @Autowired
    private lateinit var jobDescriptionFetcherService: JobDescriptionFetcherService

    @Test
    fun `should fetch job description`() {
        val result = jobDescriptionFetcherService
            .fetchJobDescription("https://example.com")

        assertNotNull(result)
        assertEquals(200, result.statusCode)
    }
}
```

## 📚 Documentation

- **Full Guide**: `docs/JOB_DESCRIPTION_FETCHER_SERVICE.md`
- **Architecture**: `docs/JOB_DESCRIPTION_FETCHER_ARCHITECTURE.md`
- **Summary**: `docs/JOB_DESCRIPTION_FETCHER_SUMMARY.md`

## 🔗 Related Classes

- Service: `JobDescriptionFetcherService`
- Implementation: `JobDescriptionFetcherServiceImpl`
- DTO: `JobDescriptionContentDTO`
- Strategy Interface: `JobDescriptionParserStrategy`
- Strategies: `Default`, `LinkedIn`, `Indeed`

## 💡 Tips

1. The service automatically selects the right strategy based on URL
2. Strategies are ordered by `@Order` annotation (lower = higher priority)
3. Default strategy acts as a fallback for any URL
4. LinkedIn and Indeed strategies currently delegate to default but can be enhanced
5. Adding new sources requires zero changes to existing code

## ⚙️ Configuration

Default settings (in `DefaultJobDescriptionParserStrategy`):
- Connect timeout: 10 seconds
- Read timeout: 30 seconds
- User-Agent: Mozilla/5.0
- Follow redirects: Enabled

To customize, modify the strategy class or create application properties.

