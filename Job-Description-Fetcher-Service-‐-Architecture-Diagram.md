```
┌─────────────────────────────────────────────────────────────────┐
│                  ApplicationServiceImpl                         │
│  (Uses JobDescriptionFetcherService to fetch job postings)      │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ uses
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│         JobDescriptionFetcherService (Interface)                │
│  - fetchJobDescription(url): JobDescriptionContentDTO           │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ implements
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│        JobDescriptionFetcherServiceImpl                         │
│  - Coordinates multiple parser strategies                       │
│  - Selects appropriate strategy based on URL                    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ delegates to
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│       JobDescriptionParserStrategy (Interface)                  │
│  - canHandle(url): Boolean                                      │
│  - fetchContent(url): JobDescriptionContentDTO                  │
│  - getSourceType(): String                                      │
└──────────────┬──────────────┬────────────────┬──────────────────┘
               │              │                │
               │              │                │
     ┌─────────▼─────┐  ┌────▼─────┐  ┌──────▼────────┐
     │   LinkedIn    │  │  Indeed  │  │    Default    │
     │   Strategy    │  │ Strategy │  │   Strategy    │
     │   (@Order 1)  │  │(@Order 2)│  │(@Order MAX)   │
     └───────────────┘  └──────────┘  └───────────────┘
              │               │                │
              │               │                │
              └───────────────┴────────────────┘
                             │
                             │ returns
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│           JobDescriptionContentDTO                              │
│  - content: String                                              │
│  - url: String                                                  │
│  - sourceType: String                                           │
│  - statusCode: Int                                              │
│  - contentType: String?                                         │
└─────────────────────────────────────────────────────────────────┘
```

## Strategy Selection Flow

```
URL Input → JobDescriptionFetcherService
                    ↓
         Check strategies in order (@Order annotation):
                    ↓
    ┌───────────────┴─────────────────┐
    │                                 │
    ▼                                 ▼
LinkedIn URL?                    Indeed URL?
    │                                 │
   Yes → LinkedIn Strategy           Yes → Indeed Strategy
    │                                 │
   No                                 No
    │                                 │
    └─────────────┬───────────────────┘
                  ↓
          Default Strategy
          (Handles all URLs)
                  ↓
        JobDescriptionContentDTO
```

## Class Relationships

```
JobDescriptionFetcherServiceImpl
    ├── depends on → List<JobDescriptionParserStrategy>
    │
    └── strategies:
        ├── LinkedInJobDescriptionParserStrategy
        │   └── depends on → DefaultJobDescriptionParserStrategy
        │
        ├── IndeedJobDescriptionParserStrategy
        │   └── depends on → DefaultJobDescriptionParserStrategy
        │
        └── DefaultJobDescriptionParserStrategy
            └── uses → Java HttpClient
```

## Sequence Diagram - Fetching a Job Description

```
User → ApplicationServiceImpl.submitApplicationUrl(url)
                    ↓
    JobDescriptionFetcherService.fetchJobDescription(url)
                    ↓
    Loop through strategies (by @Order priority):
                    ↓
        Strategy.canHandle(url)?
                    ↓
            Yes → Strategy.fetchContent(url)
                    ↓
                HttpClient.send(request)
                    ↓
                Parse response
                    ↓
            Return JobDescriptionContentDTO
                    ↓
    Return to ApplicationServiceImpl
                    ↓
    Process content (TODO: Parse and save)
```

## Extension Points

To add a new job source (e.g., Glassdoor):

1. Create `GlassdoorJobDescriptionParserStrategy`
2. Implement `JobDescriptionParserStrategy` interface
3. Add `@Component` and `@Order(n)` annotations
4. Spring Boot auto-discovers and registers it
5. Service automatically uses it based on URL matching

No changes needed to `JobDescriptionFetcherServiceImpl`!

