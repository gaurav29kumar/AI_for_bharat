# Design Document: ShelfSense AI

## Overview

ShelfSense AI is a cloud-based retail management platform that combines computer vision, AI-powered analytics, and real-time monitoring to revolutionize inventory management. The system processes CCTV camera feeds using Google Gemini AI to detect product stock levels, identify out-of-stock situations, and forecast future demand patterns.

### Key Design Principles

1. **Real-time Processing**: Minimize latency between video capture and inventory updates
2. **Scalability**: Support multiple stores and cameras with horizontal scaling
3. **Privacy-First**: Process only shelf regions, never store raw video footage
4. **AI-Powered**: Leverage Gemini AI for both vision analysis and demand forecasting
5. **Integration-Ready**: Provide comprehensive APIs for enterprise system integration

### Technology Stack

- **AI/ML**: Google Gemini AI (vision and forecasting models)
- **Video Processing**: Frame extraction and region-of-interest processing
- **Backend**: RESTful API architecture with async processing
- **Storage**: Time-series database for inventory history, relational database for configuration
- **Messaging**: Event queue for alerts and notifications
- **Deployment**: Cloud-native with containerization support

## Architecture

### System Architecture

The system follows a microservices architecture with clear separation of concerns:

```mermaid
graph TB
    subgraph "Retail Store"
        CCTV[CCTV Cameras]
    end
    
    subgraph "ShelfSense AI Platform"
        subgraph "Ingestion Layer"
            VI[Video Ingestion Service]
            FE[Frame Extractor]
        end
        
        subgraph "Processing Layer"
            CA[CCTV Analyzer]
            GEM[Gemini AI Client]
            IT[Inventory Tracker]
            DF[Demand Forecaster]
        end
        
        subgraph "Data Layer"
            TSDB[(Time-Series DB)]
            CFGDB[(Config DB)]
            CACHE[(Cache)]
        end
        
        subgraph "Application Layer"
            API[REST API]
            ALERT[Alert Service]
            WEBHOOK[Webhook Service]
        end
        
        subgraph "Presentation Layer"
            DASH[Dashboard UI]
        end
    end
    
    CCTV -->|Video Stream| VI
    VI -->|Raw Frames| FE
    FE -->|Extracted Frames| CA
    CA -->|Image + Region| GEM
    GEM -->|Analysis Results| CA
    CA -->|Stock Data| IT
    IT -->|Historical Data| DF
    IT -->|Store Levels| TSDB
    IT -->|Events| ALERT
    CFGDB -->|Shelf Regions| CA
    CACHE -->|Recent Data| API
    TSDB -->|Historical Data| API
    TSDB -->|Training Data| DF
    DF -->|Predictions| TSDB
    ALERT -->|Notifications| WEBHOOK
    API -->|Data| DASH
    
    style GEM fill:#f9f,stroke:#333,stroke-width:2px
    style TSDB fill:#bbf,stroke:#333,stroke-width:2px
    style ALERT fill:#fbb,stroke:#333,stroke-width:2px
```

### Data Flow

1. **Video Ingestion**: CCTV cameras stream video to the Video Ingestion Service
2. **Frame Extraction**: Frame Extractor samples frames at configured intervals (default: 1 FPS)
3. **Region Processing**: CCTV Analyzer crops frames to configured Shelf_Regions
4. **AI Analysis**: Gemini AI analyzes cropped images to identify products and count items
5. **Inventory Update**: Inventory Tracker updates stock levels and detects changes
6. **Event Generation**: Significant changes trigger Out_of_Stock_Events or low-stock alerts
7. **Alert Delivery**: Alert Service sends notifications via configured channels
8. **Demand Forecasting**: Demand Forecaster runs daily to generate predictions using historical data

## Components and Interfaces

### 1. Video Ingestion Service

**Responsibility**: Accept and manage CCTV camera connections

**Interface**:
```
connect_camera(camera_id: string, stream_url: string, store_id: string) -> ConnectionHandle
disconnect_camera(camera_id: string) -> bool
get_camera_status(camera_id: string) -> CameraStatus
```

**Key Behaviors**:
- Maintains persistent connections to CCTV streams
- Implements automatic reconnection with exponential backoff (30s, 60s, 120s)
- Monitors connection health and logs disconnections
- Supports RTSP, HTTP, and WebRTC protocols

### 2. Frame Extractor

**Responsibility**: Extract frames from video streams at configured intervals

**Interface**:
```
extract_frame(stream: VideoStream, timestamp: DateTime) -> Frame
set_extraction_rate(camera_id: string, fps: float) -> bool
```

**Key Behaviors**:
- Samples frames at 1 FPS by default (configurable per camera)
- Maintains frame timestamps for temporal analysis
- Implements frame buffering to handle processing delays
- Discards frames older than 30 seconds if queue exceeds capacity

### 3. CCTV Analyzer

**Responsibility**: Process frames and coordinate with Gemini AI for analysis

**Interface**:
```
analyze_frame(frame: Frame, camera_id: string) -> AnalysisResult
configure_regions(camera_id: string, regions: List[ShelfRegion]) -> bool
get_region_config(camera_id: string) -> List[ShelfRegion]
```

**Data Structures**:
```
ShelfRegion:
  - region_id: string
  - product_id: string
  - bounding_box: Rectangle (x, y, width, height)
  - camera_id: string
  - normal_capacity: int

AnalysisResult:
  - region_id: string
  - product_id: string
  - detected_count: int
  - confidence: float (0.0 to 1.0)
  - timestamp: DateTime
  - frame_id: string
```

**Key Behaviors**:
- Crops frames to configured Shelf_Region boundaries
- Sends cropped images to Gemini AI with product context
- Parses Gemini AI responses to extract stock counts
- Implements retry logic for failed AI requests (3 attempts with backoff)
- Maintains processing latency below 5 seconds for 95% of frames

### 4. Gemini AI Client

**Responsibility**: Interface with Google Gemini AI for vision and forecasting

**Interface**:
```
analyze_shelf_image(image: bytes, product_id: string, context: string) -> VisionResult
forecast_demand(product_id: string, historical_data: TimeSeries, horizon_days: int) -> ForecastResult
```

**Data Structures**:
```
VisionResult:
  - product_id: string
  - item_count: int
  - confidence: float
  - detected_products: List[string]
  - analysis_metadata: dict

ForecastResult:
  - product_id: string
  - predictions: List[DemandPoint]
  - confidence_intervals: List[ConfidenceInterval]
  - model_version: string

DemandPoint:
  - date: Date
  - predicted_units: float
  - confidence: float
```

**Key Behaviors**:
- Constructs prompts for Gemini AI with product context and counting instructions
- Handles API rate limiting and quota management
- Implements request batching where possible
- Validates and sanitizes AI responses
- Uses encrypted HTTPS connections for all API calls

### 5. Inventory Tracker

**Responsibility**: Maintain current and historical stock level records

**Interface**:
```
update_stock_level(region_id: string, count: int, confidence: float, timestamp: DateTime) -> bool
get_current_stock(product_id: string, store_id: string) -> StockLevel
get_stock_history(product_id: string, start_date: Date, end_date: Date) -> List[StockLevel]
detect_stock_events(region_id: string, new_count: int, old_count: int) -> List[StockEvent]
```

**Data Structures**:
```
StockLevel:
  - product_id: string
  - region_id: string
  - store_id: string
  - count: int
  - confidence: float
  - timestamp: DateTime
  - is_uncertain: bool

StockEvent:
  - event_type: enum (OUT_OF_STOCK, LOW_STOCK, RESTOCKED)
  - product_id: string
  - region_id: string
  - old_count: int
  - new_count: int
  - timestamp: DateTime
```

**Key Behaviors**:
- Updates stock levels only when change exceeds 10% threshold
- Flags measurements as uncertain when confidence < 0.7
- Generates StockEvents for significant changes (out-of-stock, low-stock, restock)
- Stores stock history in time-series database with 90-day retention
- Implements efficient querying for historical analytics

### 6. Demand Forecaster

**Responsibility**: Generate demand predictions using AI and historical data

**Interface**:
```
generate_forecast(product_id: string, horizons: List[int]) -> ForecastResult
update_forecasts_daily() -> bool
evaluate_forecast_accuracy(product_id: string, forecast_date: Date) -> AccuracyMetrics
```

**Data Structures**:
```
AccuracyMetrics:
  - product_id: string
  - forecast_date: Date
  - actual_demand: float
  - predicted_demand: float
  - error_percentage: float
  - within_confidence_interval: bool
```

**Key Behaviors**:
- Runs daily at configured time (default: 2 AM local time)
- Requires minimum 30 days of historical data before generating forecasts
- Generates predictions for 7-day, 14-day, and 30-day horizons
- Uses Gemini AI to analyze patterns including seasonality, trends, and anomalies
- Flags predictions for review when actual demand deviates by >25%
- Stores forecast accuracy metrics for model improvement

### 7. Alert Service

**Responsibility**: Deliver notifications to store managers and analysts

**Interface**:
```
send_alert(alert: Alert, recipients: List[User]) -> bool
configure_alert_preferences(user_id: string, preferences: AlertPreferences) -> bool
get_alert_history(store_id: string, start_date: Date, end_date: Date) -> List[Alert]
```

**Data Structures**:
```
Alert:
  - alert_id: string
  - alert_type: enum (OUT_OF_STOCK, LOW_STOCK, FORECAST_DEVIATION)
  - product_id: string
  - store_id: string
  - region_id: string
  - message: string
  - severity: enum (LOW, MEDIUM, HIGH, CRITICAL)
  - timestamp: DateTime

AlertPreferences:
  - user_id: string
  - channels: List[enum (EMAIL, SMS, DASHBOARD, WEBHOOK)]
  - severity_threshold: enum
  - quiet_hours: TimeRange
```

**Key Behaviors**:
- Delivers alerts within 30 seconds of event generation
- Supports multiple delivery channels (email, SMS, dashboard, webhook)
- Respects user-configured quiet hours and severity thresholds
- Implements alert deduplication (no duplicate alerts within 5 minutes)
- Maintains alert delivery logs for audit purposes

### 8. REST API

**Responsibility**: Provide external access to system data and functionality

**Endpoints**:
```
GET /api/v1/stores/{store_id}/inventory
  - Returns current stock levels for all products in a store
  - Query params: product_id (optional filter)

GET /api/v1/products/{product_id}/stock-history
  - Returns historical stock levels
  - Query params: start_date, end_date, store_id

GET /api/v1/products/{product_id}/forecast
  - Returns demand predictions
  - Query params: horizon (7, 14, or 30 days)

POST /api/v1/cameras/{camera_id}/regions
  - Creates or updates shelf region configuration
  - Body: ShelfRegion object

GET /api/v1/alerts
  - Returns alert history
  - Query params: store_id, start_date, end_date, severity

POST /api/v1/webhooks
  - Registers webhook endpoint for event notifications
  - Body: webhook_url, event_types, auth_token

GET /api/v1/analytics/metrics
  - Returns aggregated metrics
  - Query params: metric_type, store_id, time_period
```

**Key Behaviors**:
- Requires JWT authentication for all endpoints
- Returns JSON responses with consistent error format
- Implements rate limiting (1000 requests/hour per API key)
- Provides pagination for large result sets (default: 100 items per page)
- Returns appropriate HTTP status codes (200, 400, 401, 404, 429, 500)
- Responds within 2 seconds for 99% of requests

## Data Models

### Database Schema

**Configuration Database (Relational)**:

```
stores:
  - store_id: UUID (PK)
  - store_name: string
  - location: string
  - timezone: string
  - operating_hours: JSON
  - created_at: timestamp

cameras:
  - camera_id: UUID (PK)
  - store_id: UUID (FK)
  - camera_name: string
  - stream_url: string
  - status: enum (CONNECTED, DISCONNECTED, ERROR)
  - last_frame_time: timestamp
  - created_at: timestamp

shelf_regions:
  - region_id: UUID (PK)
  - camera_id: UUID (FK)
  - product_id: string
  - bounding_box: JSON {x, y, width, height}
  - normal_capacity: int
  - created_at: timestamp
  - updated_at: timestamp

users:
  - user_id: UUID (PK)
  - email: string
  - role: enum (STORE_MANAGER, RETAIL_ANALYST, ADMIN)
  - store_id: UUID (FK, nullable)
  - alert_preferences: JSON
  - created_at: timestamp

api_keys:
  - key_id: UUID (PK)
  - user_id: UUID (FK)
  - key_hash: string
  - rate_limit: int
  - created_at: timestamp
  - expires_at: timestamp
```

**Time-Series Database**:

```
stock_levels:
  - timestamp: DateTime (indexed)
  - product_id: string (indexed)
  - region_id: UUID (indexed)
  - store_id: UUID (indexed)
  - count: int
  - confidence: float
  - is_uncertain: bool
  - retention: 90 days

demand_forecasts:
  - timestamp: DateTime (indexed)
  - product_id: string (indexed)
  - store_id: UUID (indexed)
  - forecast_date: Date
  - horizon_days: int
  - predicted_units: float
  - confidence_lower: float
  - confidence_upper: float
  - model_version: string
  - retention: 365 days

alerts:
  - timestamp: DateTime (indexed)
  - alert_id: UUID
  - alert_type: string
  - product_id: string (indexed)
  - store_id: UUID (indexed)
  - region_id: UUID
  - severity: string
  - message: string
  - delivered: bool
  - retention: 180 days

performance_metrics:
  - timestamp: DateTime (indexed)
  - metric_name: string (indexed)
  - metric_value: float
  - component: string
  - retention: 30 days
```

### Cache Strategy

**Redis Cache**:
- Current stock levels (TTL: 60 seconds)
- Latest forecasts (TTL: 24 hours)
- Camera connection status (TTL: 30 seconds)
- API rate limit counters (TTL: 1 hour)
- User session data (TTL: 24 hours)

## Correctness Properties


*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Video Processing Properties

**Property 1: Frame processing rate meets minimum threshold**
*For any* connected CCTV camera feed, the CCTV_Analyzer should process frames at a rate of at least 1 frame per second over any 60-second measurement window.
**Validates: Requirements 1.1**

**Property 2: Frame-to-AI latency bound**
*For any* video frame processed, the time between frame extraction and sending to Gemini_AI should be less than 2 seconds.
**Validates: Requirements 1.2**

**Property 3: AI response parsing completeness**
*For any* Gemini_AI analysis response, the CCTV_Analyzer should successfully extract both product identification and stock level information.
**Validates: Requirements 1.3**

**Property 4: Disconnection triggers reconnection attempts**
*For any* camera disconnection event, the system should log the disconnection and initiate reconnection attempts at 30-second intervals.
**Validates: Requirements 1.4**

**Property 5: Processing latency percentile compliance**
*For any* set of 100 consecutive frames, at least 95 frames should have end-to-end processing latency below 5 seconds.
**Validates: Requirements 1.5**

### Configuration Properties

**Property 6: Shelf region validation**
*For any* shelf region creation request, the system should reject regions that either lack a product identifier or have bounding boxes outside camera frame dimensions.
**Validates: Requirements 2.2, 2.3**

**Property 7: Configuration persistence round-trip**
*For any* valid shelf region configuration, creating the configuration and then querying storage should return an equivalent configuration.
**Validates: Requirements 2.4**

**Property 8: Configuration propagation timing**
*For any* shelf region configuration update, the CCTV_Analyzer should reflect the new configuration within 10 seconds.
**Validates: Requirements 2.5**

### Inventory Tracking Properties

**Property 9: Gemini AI invocation for analysis**
*For any* shelf region analysis request, the Inventory_Tracker should invoke Gemini_AI vision capabilities.
**Validates: Requirements 3.1**

**Property 10: Stock level update threshold**
*For any* new stock level measurement, the Inventory_Tracker should update the recorded count if and only if the change exceeds 10% of the previous value.
**Validates: Requirements 3.2**

**Property 11: Low confidence flagging**
*For any* stock level measurement with confidence below 0.7, the Inventory_Tracker should flag the measurement as uncertain.
**Validates: Requirements 3.4**

**Property 12: Data record completeness**
*For any* stock level measurement, alert, or demand forecast generated by the system, the record should contain all required fields including timestamps, identifiers, and confidence scores where applicable.
**Validates: Requirements 3.3, 4.4, 5.4**

### Alert Properties

**Property 13: Out-of-stock event generation**
*For any* shelf region where stock level reaches zero, the system should generate an Out_of_Stock_Event.
**Validates: Requirements 4.1**

**Property 14: Alert delivery timing**
*For any* Out_of_Stock_Event generated, an alert should be delivered to the assigned store manager within 30 seconds.
**Validates: Requirements 4.2**

**Property 15: Low stock threshold alerting**
*For any* shelf region where stock level falls below 20% of normal capacity, the system should send a low-stock alert.
**Validates: Requirements 4.3**

**Property 16: Alert channel preference compliance**
*For any* alert sent to a user with configured alert preferences, the alert should be delivered through all specified channels (email, SMS, dashboard, or webhook).
**Validates: Requirements 4.5**

### Demand Forecasting Properties

**Property 17: Historical data requirement**
*For any* product with less than 30 days of historical stock level data, the Demand_Forecaster should not generate demand predictions.
**Validates: Requirements 5.2**

**Property 18: Forecast structure completeness**
*For any* demand forecast generated, the forecast should include predictions for all three time horizons (7-day, 14-day, and 30-day) and each prediction should include a confidence score.
**Validates: Requirements 5.3, 5.4**

**Property 19: Forecast deviation flagging**
*For any* demand forecast where actual demand deviates from the prediction by more than 25%, the system should flag the forecast for review.
**Validates: Requirements 5.6**

### Analytics Properties

**Property 20: Historical query completeness**
*For any* product and time period within the 90-day retention window, querying stock level history should return all recorded measurements for that product and period.
**Validates: Requirements 6.1**

**Property 21: Report metrics calculation**
*For any* historical data set, generated reports should include calculations for average stock level, stockout frequency, and restock intervals.
**Validates: Requirements 6.2**

**Property 22: Significant change detection**
*For any* two time periods being compared, if inventory patterns differ by more than a defined threshold, the system should identify and report the change as significant.
**Validates: Requirements 6.4**

**Property 23: Export format validity**
*For any* historical data export request, the system should produce output that is valid CSV or JSON (as requested) and can be successfully parsed by standard parsers.
**Validates: Requirements 6.5**

### Multi-Store Properties

**Property 24: Inventory filtering correctness**
*For any* inventory query with store location or camera identifier filters, all returned results should match the specified filter criteria.
**Validates: Requirements 7.3**

**Property 25: Cross-store aggregation accuracy**
*For any* set of stores, network-wide aggregated metrics should equal the sum of individual store metrics for additive measures (total stock, total stockouts) and the weighted average for ratio measures (average stock level).
**Validates: Requirements 7.4**

### Performance Properties

**Property 26: Frame queuing under load**
*For any* situation where processing capacity is exceeded, incoming frames should be added to a queue rather than dropped, maintaining frame order.
**Validates: Requirements 8.3**

**Property 27: Performance metrics logging**
*For any* processing operation, the system should log performance metrics including processing time, queue depth (if applicable), and operation type.
**Validates: Requirements 8.5**

### Security and Privacy Properties

**Property 28: Region isolation in analysis**
*For any* video frame processed, only the pixels within configured shelf region boundaries should be sent to Gemini_AI for analysis.
**Validates: Requirements 9.1**

**Property 29: Video data non-persistence**
*For any* video frame processed, the raw frame data should not be written to long-term storage (database or file system), only to temporary processing buffers with TTL < 60 seconds.
**Validates: Requirements 9.2**

**Property 30: Encrypted AI communication**
*For any* request sent to Gemini_AI, the connection should use HTTPS protocol with TLS 1.2 or higher.
**Validates: Requirements 9.3**

**Property 31: Audit log generation**
*For any* data access operation or system configuration change, an audit log entry should be created with timestamp, user identifier, operation type, and affected resources.
**Validates: Requirements 9.4**

**Property 32: Face blurring when enabled**
*For any* frame processed when face blurring is enabled, detected human faces should be obscured before any storage or transmission.
**Validates: Requirements 9.5**

### API Properties

**Property 33: Authenticated API response format**
*For any* API request with valid authentication credentials, the response should be valid JSON that can be successfully parsed.
**Validates: Requirements 10.3**

**Property 34: Webhook delivery for events**
*For any* Out_of_Stock_Event or Alert generated, if webhooks are configured for that event type, the system should POST the event data to all registered webhook URLs.
**Validates: Requirements 10.4**

**Property 35: Rate limit response compliance**
*For any* API request that exceeds the configured rate limit, the response should have HTTP status code 429 and include a Retry-After header.
**Validates: Requirements 10.6**

## Error Handling

### Error Categories and Strategies

**1. Video Feed Errors**
- **Connection Loss**: Implement exponential backoff reconnection (30s, 60s, 120s, max 5 minutes)
- **Corrupted Frames**: Skip corrupted frames, log error, continue processing
- **Stream Format Issues**: Attempt format detection and conversion, alert if unsupported

**2. AI Service Errors**
- **API Rate Limiting**: Implement request queuing and backoff, respect rate limit headers
- **API Timeouts**: Retry up to 3 times with exponential backoff (1s, 2s, 4s)
- **Invalid Responses**: Log error, mark measurement as uncertain, continue operation
- **Quota Exceeded**: Alert administrators, queue requests for later processing

**3. Data Storage Errors**
- **Database Connection Loss**: Implement connection pooling with automatic reconnection
- **Write Failures**: Retry writes up to 3 times, log to dead letter queue if all fail
- **Query Timeouts**: Implement query timeout limits, return partial results with warning

**4. Alert Delivery Errors**
- **Email/SMS Failures**: Retry delivery up to 3 times, log failed deliveries for manual review
- **Webhook Failures**: Retry with exponential backoff, mark webhook as unhealthy after 5 consecutive failures
- **Channel Unavailable**: Attempt delivery through alternative configured channels

**5. Configuration Errors**
- **Invalid Shelf Regions**: Return validation error with specific issue description
- **Conflicting Configurations**: Reject new configuration, return current valid state
- **Missing Required Fields**: Return 400 Bad Request with field-level error details

### Error Response Format

All API errors follow consistent JSON structure:
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error description",
    "details": {
      "field": "specific_field_name",
      "reason": "validation_failed"
    },
    "request_id": "unique-request-identifier",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Graceful Degradation

- **AI Service Unavailable**: Continue processing with last known stock levels, alert administrators
- **Forecasting Failures**: Serve cached forecasts with staleness indicator
- **Partial System Outage**: Continue operating available components, clearly indicate degraded functionality
- **High Load**: Prioritize critical operations (out-of-stock detection) over analytics queries

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit tests and property-based tests as complementary approaches:

- **Unit Tests**: Verify specific examples, edge cases, and error conditions
- **Property Tests**: Verify universal properties across all inputs through randomized testing

Both testing approaches are necessary for comprehensive coverage. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide input space.

### Property-Based Testing Configuration

**Framework Selection**: 
- Python: Use `hypothesis` library
- TypeScript/JavaScript: Use `fast-check` library
- Java: Use `jqwik` library
- Go: Use `gopter` library

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: shelfsense-ai, Property {number}: {property_text}`

**Property Test Implementation**:
- Each correctness property listed above must be implemented as a single property-based test
- Tests should generate random valid inputs covering the full input space
- Tests should verify the property holds for all generated inputs
- Failed tests should provide minimal counterexamples for debugging

### Unit Testing Focus

Unit tests should focus on:
- **Specific Examples**: Concrete scenarios demonstrating correct behavior
- **Edge Cases**: Boundary conditions (empty lists, zero values, maximum values)
- **Error Conditions**: Invalid inputs, network failures, timeout scenarios
- **Integration Points**: Component interactions and data flow between services

Avoid writing excessive unit tests for scenarios already covered by property tests. Property tests handle comprehensive input coverage through randomization.

### Test Coverage by Component

**CCTV Analyzer**:
- Property tests: Frame processing rate, latency bounds, AI response parsing
- Unit tests: Specific frame formats, reconnection logic, region cropping edge cases

**Inventory Tracker**:
- Property tests: Update thresholds, confidence flagging, data completeness
- Unit tests: Specific stock level transitions, event generation examples

**Demand Forecaster**:
- Property tests: Historical data requirements, forecast structure, deviation flagging
- Unit tests: Specific forecasting scenarios, edge cases with sparse data

**Alert Service**:
- Property tests: Delivery timing, channel preferences, event generation
- Unit tests: Specific alert formats, delivery failure scenarios

**REST API**:
- Property tests: Authentication, response formats, rate limiting
- Unit tests: Specific endpoint behaviors, error responses, pagination

### Integration Testing

- End-to-end flows: Camera connection → frame processing → stock update → alert delivery
- Multi-component scenarios: Configuration changes propagating through system
- Performance testing: Load testing with multiple concurrent camera feeds
- Failure scenarios: Component failures and recovery behavior

### Test Data Generation

For property-based tests, generate:
- Random video frames with varying dimensions and content
- Random shelf regions with valid and invalid bounding boxes
- Random stock levels and confidence scores
- Random time series data for forecasting
- Random API requests with various authentication states

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every pull request
- Run integration tests nightly
- Run performance tests weekly
- Monitor test execution time and flakiness
