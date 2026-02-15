# Design Document: Public Transit Accessibility Guide

## Overview

The Public Transit Accessibility Guide is a three-layer AI-powered system that provides real-time accessibility information for public transit. The system combines computer vision analysis of Street View imagery, crowdsourced real-time reporting with AI verification, and intelligent accessible routing to help users with mobility needs navigate public transit confidently.

### System Architecture Philosophy

The design follows a layered approach where each layer builds upon the previous:
1. **Base Layer**: AI vision creates comprehensive baseline accessibility data
2. **Dynamic Layer**: Real-time crowdsourced reports update the baseline with current conditions
3. **Intelligence Layer**: Routing algorithms use the combined data to plan accessible journeys

This architecture ensures the system has value from day one (pre-populated data) while continuously improving through crowdsourcing and automated verification.

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Mobile Client"
        UI[React Native UI]
        Camera[Camera Module]
        Maps[Map Display]
    end
    
    subgraph "API Gateway"
        Gateway[FastAPI Gateway]
        Auth[Authentication]
        RateLimit[Rate Limiting]
    end
    
    subgraph "Core Services"
        ReportService[Report Service]
        RouteService[Route Service]
        ProfileService[Profile Service]
    end
    
    subgraph "AI Services"
        VisionService[Vision Analysis Service]
        VerificationService[Verification Service]
        RevalidationService[Re-validation Service]
    end
    
    subgraph "External APIs"
        StreetView[Google Street View API]
        SocialMedia[Social Media APIs]
        TransitAuth[Transit Authority APIs]
        GTFS[GTFS Feeds]
    end
    
    subgraph "Data Layer"
        PostgreSQL[(PostgreSQL + PostGIS)]
        Redis[(Redis Cache)]
        S3[S3 Photo Storage]
    end
    
    subgraph "Routing Engine"
        OTP[OpenTripPlanner]
        AccessFilter[Accessibility Filter]
    end
    
    UI --> Gateway
    Camera --> Gateway
    Maps --> Gateway
    
    Gateway --> Auth
    Gateway --> RateLimit
    Gateway --> ReportService
    Gateway --> RouteService
    Gateway --> ProfileService
    
    ReportService --> VerificationService
    ReportService --> PostgreSQL
    ReportService --> S3
    
    RouteService --> OTP
    RouteService --> AccessFilter
    RouteService --> Redis
    
    ProfileService --> PostgreSQL
    ProfileService --> Redis
    
    VisionService --> StreetView
    VisionService --> PostgreSQL
    
    VerificationService --> SocialMedia
    VerificationService --> TransitAuth
    VerificationService --> VisionService
    
    RevalidationService --> SocialMedia
    RevalidationService --> TransitAuth
    RevalidationService --> PostgreSQL
    
    OTP --> GTFS
    AccessFilter --> PostgreSQL
```

### Technology Stack

**Mobile Application:**
- React Native for cross-platform iOS/Android development
- React Native Maps with Mapbox for mapping
- React Native Camera for photo capture
- AsyncStorage for offline caching

**Backend Services:**
- Python FastAPI for REST API (async support, automatic OpenAPI docs)
- Uvicorn ASGI server for production deployment
- Pydantic for request/response validation

**Computer Vision:**
- PyTorch for deep learning framework
- YOLOv8 for object detection (curb cuts, benches, shelters, obstructions)
- Detectron2 for instance segmentation (sidewalk boundaries)
- OpenCV for image preprocessing
- Tesseract OCR for sign text extraction

**Data Storage:**
- PostgreSQL 15+ with PostGIS extension for geospatial data
- Redis 7+ for caching and session management
- AWS S3 (or compatible) for photo storage

**Routing:**
- OpenTripPlanner 2.x for multi-modal transit routing
- Custom accessibility filter layer

**External Integrations:**
- Google Street View Static API for image retrieval
- Twitter API v2 for social media scanning
- Transit authority REST APIs (agency-specific)
- GTFS and GTFS-Realtime feeds

## Components and Interfaces

### 1. Street View Analyzer Service

**Purpose:** Fetches Street View images and performs computer vision analysis to detect accessibility features.

**Key Components:**

```python
class StreetViewAnalyzer:
    """Analyzes Street View images to detect accessibility features."""
    
    def fetch_street_view_images(
        self,
        latitude: float,
        longitude: float,
        headings: List[int] = [0, 90, 180, 270]
    ) -> List[StreetViewImage]:
        """
        Fetches Street View images from multiple angles.
        
        Args:
            latitude: Stop latitude
            longitude: Stop longitude
            headings: Camera angles in degrees
            
        Returns:
            List of StreetViewImage objects with image data and metadata
        """
        pass
    
    def detect_accessibility_features(
        self,
        images: List[StreetViewImage]
    ) -> AccessibilityFeatures:
        """
        Runs computer vision models to detect accessibility features.
        
        Args:
            images: List of Street View images from different angles
            
        Returns:
            AccessibilityFeatures object with detected features and confidence scores
        """
        pass
    
    def create_accessibility_profile(
        self,
        stop_id: str,
        features: AccessibilityFeatures
    ) -> AccessibilityProfile:
        """
        Creates an accessibility profile from detected features.
        
        Args:
            stop_id: Unique identifier for the transit stop
            features: Detected accessibility features
            
        Returns:
            AccessibilityProfile ready for database storage
        """
        pass
```

**Computer Vision Models:**

1. **Curb Cut Detector** (YOLOv8 Custom Model)
   - Trained on labeled dataset of curb cuts vs. curbs without cuts
   - Outputs: bounding box, confidence score, cut width estimate

2. **Sidewalk Analyzer** (Detectron2 Segmentation)
   - Segments sidewalk area from image
   - Calculates width by analyzing segmentation mask
   - Detects obstructions within sidewalk area

3. **Amenity Detector** (YOLOv8 Multi-Class)
   - Detects: benches, shelters, trash cans, bike racks
   - Outputs: class label, bounding box, confidence score

4. **Elevator Detector** (YOLOv8 Custom Model)
   - Detects elevator doors and call buttons
   - Outputs: presence, location, confidence score

5. **Sign Text Extractor** (Tesseract OCR)
   - Extracts text from accessibility signage
   - Identifies keywords: "accessible", "elevator", "ramp", etc.

**Interface:**

```python
@dataclass
class AccessibilityFeatures:
    curb_cut_present: bool
    curb_cut_confidence: float
    sidewalk_width_meters: Optional[float]
    sidewalk_confidence: float
    has_bench: bool
    bench_confidence: float
    has_shelter: bool
    shelter_confidence: float
    has_elevator: bool
    elevator_confidence: float
    obstructions: List[Obstruction]
    detected_signs: List[str]
    
@dataclass
class Obstruction:
    type: str  # "construction", "debris", "vehicle", "vegetation"
    bounding_box: BoundingBox
    confidence: float
```

### 2. Report Service

**Purpose:** Handles user-submitted accessibility reports with photo uploads.

**Key Components:**

```python
class ReportService:
    """Manages user accessibility reports."""
    
    def submit_report(
        self,
        user_id: str,
        stop_id: str,
        issue_type: IssueType,
        description: Optional[str],
        photos: List[UploadFile],
        location: GeoPoint
    ) -> Report:
        """
        Accepts and stores a user accessibility report.
        
        Args:
            user_id: Authenticated user identifier
            stop_id: Transit stop identifier
            issue_type: Type of accessibility issue
            description: Optional text description
            photos: List of uploaded photo files
            location: GPS coordinates where report was created
            
        Returns:
            Report object with unique ID and pending verification status
        """
        pass
    
    def get_report_status(
        self,
        report_id: str
    ) -> ReportStatus:
        """
        Retrieves the current verification status of a report.
        
        Args:
            report_id: Unique report identifier
            
        Returns:
            ReportStatus with verification state and confidence score
        """
        pass
    
    def get_reports_for_stop(
        self,
        stop_id: str,
        since: datetime,
        verified_only: bool = True
    ) -> List[Report]:
        """
        Retrieves reports for a specific stop.
        
        Args:
            stop_id: Transit stop identifier
            since: Only return reports after this timestamp
            verified_only: If True, only return verified reports
            
        Returns:
            List of Report objects
        """
        pass
```

**Interface:**

```python
class IssueType(Enum):
    BROKEN_ELEVATOR = "broken_elevator"
    CONSTRUCTION = "construction"
    BLOCKED_PATH = "blocked_path"
    MISSING_CURB_CUT = "missing_curb_cut"
    TEMPORARY_OBSTRUCTION = "temporary_obstruction"
    BROKEN_RAMP = "broken_ramp"
    OTHER = "other"

@dataclass
class Report:
    report_id: str
    user_id: str
    stop_id: str
    issue_type: IssueType
    description: Optional[str]
    photo_urls: List[str]
    location: GeoPoint
    timestamp: datetime
    verification_status: VerificationStatus
    confidence_score: float
```

### 3. Verification Service

**Purpose:** Validates user reports using AI analysis of photos, social media, transit authority data, and crowd consensus.

**Key Components:**

```python
class VerificationService:
    """Verifies user reports using multiple data sources."""
    
    def verify_report(
        self,
        report: Report
    ) -> VerificationResult:
        """
        Performs multi-source verification of a report.
        
        Args:
            report: The report to verify
            
        Returns:
            VerificationResult with confidence score and evidence
        """
        pass
    
    def analyze_report_photos(
        self,
        photos: List[str]
    ) -> PhotoAnalysisResult:
        """
        Uses computer vision to analyze report photos.
        
        Args:
            photos: List of photo URLs
            
        Returns:
            PhotoAnalysisResult indicating if photos support the reported issue
        """
        pass
    
    def scan_social_media(
        self,
        stop_id: str,
        issue_type: IssueType,
        time_window: timedelta
    ) -> SocialMediaEvidence:
        """
        Scans social media for corroborating posts.
        
        Args:
            stop_id: Transit stop identifier
            issue_type: Type of issue to search for
            time_window: How far back to search
            
        Returns:
            SocialMediaEvidence with matching posts and sentiment
        """
        pass
    
    def check_transit_authority(
        self,
        stop_id: str,
        issue_type: IssueType
    ) -> TransitAuthorityEvidence:
        """
        Checks official transit authority sources.
        
        Args:
            stop_id: Transit stop identifier
            issue_type: Type of issue to check
            
        Returns:
            TransitAuthorityEvidence with official alerts or status
        """
        pass
    
    def calculate_confidence_score(
        self,
        photo_analysis: PhotoAnalysisResult,
        social_evidence: SocialMediaEvidence,
        authority_evidence: TransitAuthorityEvidence,
        crowd_consensus: CrowdConsensus
    ) -> float:
        """
        Calculates overall confidence score from all evidence sources.
        
        Args:
            photo_analysis: Results from photo analysis
            social_evidence: Results from social media scan
            authority_evidence: Results from transit authority check
            crowd_consensus: Results from crowd consensus analysis
            
        Returns:
            Confidence score between 0.0 and 1.0
        """
        pass
```

**Verification Algorithm:**

```python
def calculate_confidence_score(
    photo_analysis: PhotoAnalysisResult,
    social_evidence: SocialMediaEvidence,
    authority_evidence: TransitAuthorityEvidence,
    crowd_consensus: CrowdConsensus
) -> float:
    """
    Weighted confidence score calculation:
    - Photo analysis: 40% weight (direct visual evidence)
    - Transit authority: 30% weight (official source)
    - Social media: 15% weight (corroboration)
    - Crowd consensus: 15% weight (multiple independent reports)
    
    Minimum threshold for verification: 0.65
    """
    score = (
        photo_analysis.confidence * 0.40 +
        authority_evidence.confidence * 0.30 +
        social_evidence.confidence * 0.15 +
        crowd_consensus.confidence * 0.15
    )
    return min(1.0, max(0.0, score))
```

**Interface:**

```python
@dataclass
class VerificationResult:
    verified: bool
    confidence_score: float
    photo_analysis: PhotoAnalysisResult
    social_evidence: SocialMediaEvidence
    authority_evidence: TransitAuthorityEvidence
    crowd_consensus: CrowdConsensus
    verification_timestamp: datetime

class VerificationStatus(Enum):
    PENDING = "pending"
    VERIFIED = "verified"
    REJECTED = "rejected"
    NEEDS_MORE_DATA = "needs_more_data"
```

### 4. Re-validation Service

**Purpose:** Automatically re-checks resolved issues after 48 hours to update accessibility status.

**Key Components:**

```python
class RevalidationService:
    """Automatically re-validates expired accessibility reports."""
    
    def schedule_revalidation(
        self,
        report_id: str,
        expiration_hours: int = 48
    ) -> None:
        """
        Schedules a report for re-validation.
        
        Args:
            report_id: Report to re-validate
            expiration_hours: Hours until re-validation (default 48)
        """
        pass
    
    def revalidate_report(
        self,
        report_id: str
    ) -> RevalidationResult:
        """
        Re-validates an expired report.
        
        Args:
            report_id: Report to re-validate
            
        Returns:
            RevalidationResult indicating if issue persists or is resolved
        """
        pass
    
    def process_revalidation_queue(self) -> None:
        """
        Background task that processes expired reports.
        Runs every hour to check for reports needing re-validation.
        """
        pass
```

**Re-validation Logic:**

```python
def revalidate_report(report_id: str) -> RevalidationResult:
    """
    Re-validation decision tree:
    
    1. Check for new user reports at same location
       - If new reports confirm issue persists: extend 48 hours
       - If new reports say issue resolved: mark resolved
    
    2. Check social media for recent posts
       - If posts mention issue: extend 48 hours
       - If posts mention resolution: mark resolved
    
    3. Check transit authority updates
       - If official alert still active: extend 48 hours
       - If alert cleared: mark resolved
    
    4. If no new information:
       - Reduce confidence score by 20%
       - Request user verification
       - Extend 24 hours
    """
    pass
```

**Interface:**

```python
@dataclass
class RevalidationResult:
    report_id: str
    status: RevalidationStatus
    new_confidence_score: float
    evidence: List[str]
    next_revalidation: Optional[datetime]

class RevalidationStatus(Enum):
    ISSUE_PERSISTS = "issue_persists"
    ISSUE_RESOLVED = "issue_resolved"
    INCONCLUSIVE = "inconclusive"
```

### 5. Route Service

**Purpose:** Plans accessible transit routes using OpenTripPlanner with custom accessibility filtering.

**Key Components:**

```python
class RouteService:
    """Plans accessible transit routes."""
    
    def plan_route(
        self,
        origin: GeoPoint,
        destination: GeoPoint,
        accessible_only: bool,
        departure_time: datetime,
        user_requirements: AccessibilityRequirements
    ) -> List[Route]:
        """
        Plans transit routes with accessibility filtering.
        
        Args:
            origin: Starting location
            destination: Ending location
            accessible_only: If True, filter out inaccessible stops
            departure_time: Desired departure time
            user_requirements: User's specific accessibility needs
            
        Returns:
            List of Route objects ranked by accessibility and travel time
        """
        pass
    
    def filter_accessible_routes(
        self,
        routes: List[Route],
        requirements: AccessibilityRequirements
    ) -> List[Route]:
        """
        Filters routes based on accessibility requirements.
        
        Args:
            routes: Candidate routes from OpenTripPlanner
            requirements: User's accessibility requirements
            
        Returns:
            Filtered list of accessible routes
        """
        pass
    
    def calculate_route_confidence(
        self,
        route: Route
    ) -> float:
        """
        Calculates overall accessibility confidence for a route.
        
        Args:
            route: Route to analyze
            
        Returns:
            Confidence score (minimum of all stops in route)
        """
        pass
    
    def rank_routes(
        self,
        routes: List[Route]
    ) -> List[Route]:
        """
        Ranks routes by accessibility confidence, travel time, and comfort.
        
        Args:
            routes: List of accessible routes
            
        Returns:
            Sorted list with best routes first
        """
        pass
```

**Accessibility Filtering Algorithm:**

```python
def filter_accessible_routes(
    routes: List[Route],
    requirements: AccessibilityRequirements
) -> List[Route]:
    """
    For each route:
    1. Get accessibility profile for each stop
    2. Check if stop meets user requirements:
       - If requires_curb_cuts: check curb_cut_present
       - If requires_elevator: check has_elevator
       - If requires_wide_sidewalk: check sidewalk_width >= threshold
       - If requires_shelter: check has_shelter
    3. Check for active accessibility issues at each stop
    4. If any stop fails requirements, exclude entire route
    5. Calculate route confidence (minimum stop confidence)
    6. Return only routes where all stops meet requirements
    """
    pass

def rank_routes(routes: List[Route]) -> List[Route]:
    """
    Ranking formula:
    score = (confidence * 0.5) + (time_factor * 0.3) + (comfort * 0.2)
    
    Where:
    - confidence: minimum accessibility confidence across all stops
    - time_factor: 1.0 - (travel_time / max_travel_time)
    - comfort: average of (has_shelter + has_bench) across stops
    """
    pass
```

**Interface:**

```python
@dataclass
class AccessibilityRequirements:
    requires_curb_cuts: bool
    requires_elevator: bool
    requires_wide_sidewalk: bool
    min_sidewalk_width_meters: float
    requires_shelter: bool
    requires_bench: bool
    avoid_stairs: bool

@dataclass
class Route:
    route_id: str
    origin: GeoPoint
    destination: GeoPoint
    stops: List[Stop]
    legs: List[Leg]
    total_duration_seconds: int
    total_distance_meters: float
    accessibility_confidence: float
    warnings: List[AccessibilityWarning]

@dataclass
class AccessibilityWarning:
    stop_id: str
    stop_name: str
    issue_type: IssueType
    description: str
    confidence: float
    reported_at: datetime
```

### 6. Profile Service

**Purpose:** Manages accessibility profiles for transit stops.

**Key Components:**

```python
class ProfileService:
    """Manages accessibility profiles for transit stops."""
    
    def get_profile(
        self,
        stop_id: str
    ) -> AccessibilityProfile:
        """
        Retrieves the current accessibility profile for a stop.
        
        Args:
            stop_id: Transit stop identifier
            
        Returns:
            AccessibilityProfile with current accessibility status
        """
        pass
    
    def update_profile(
        self,
        stop_id: str,
        updates: ProfileUpdate
    ) -> AccessibilityProfile:
        """
        Updates an accessibility profile based on verified reports.
        
        Args:
            stop_id: Transit stop identifier
            updates: Changes to apply to the profile
            
        Returns:
            Updated AccessibilityProfile
        """
        pass
    
    def get_nearby_profiles(
        self,
        location: GeoPoint,
        radius_meters: float
    ) -> List[AccessibilityProfile]:
        """
        Retrieves profiles for stops near a location.
        
        Args:
            location: Center point for search
            radius_meters: Search radius
            
        Returns:
            List of AccessibilityProfile objects within radius
        """
        pass
    
    def merge_conflicting_data(
        self,
        existing: AccessibilityProfile,
        new_data: ProfileUpdate
    ) -> AccessibilityProfile:
        """
        Merges new data with existing profile, resolving conflicts.
        
        Args:
            existing: Current profile
            new_data: New data to merge
            
        Returns:
            Merged AccessibilityProfile
        """
        pass
```

**Conflict Resolution Strategy:**

```python
def merge_conflicting_data(
    existing: AccessibilityProfile,
    new_data: ProfileUpdate
) -> AccessibilityProfile:
    """
    Conflict resolution rules:
    
    1. Recency: More recent data preferred
    2. Confidence: Higher confidence data preferred
    3. Source priority: Transit authority > Verified reports > AI vision
    4. Negative reports: "Broken" reports override "Working" status
    5. Expiration: Data older than 90 days gets reduced confidence
    
    For each field:
    - If new_data.timestamp > existing.timestamp + 7 days: use new_data
    - Else if new_data.confidence > existing.confidence + 0.2: use new_data
    - Else if new_data.source_priority > existing.source_priority: use new_data
    - Else: keep existing
    """
    pass
```

**Interface:**

```python
@dataclass
class AccessibilityProfile:
    stop_id: str
    stop_name: str
    location: GeoPoint
    curb_cut_present: bool
    curb_cut_confidence: float
    sidewalk_width_meters: Optional[float]
    sidewalk_confidence: float
    has_bench: bool
    bench_confidence: float
    has_shelter: bool
    shelter_confidence: float
    has_elevator: bool
    elevator_status: ElevatorStatus
    elevator_confidence: float
    active_issues: List[ActiveIssue]
    last_updated: datetime
    data_source: DataSource
    historical_changes: List[ProfileChange]

class ElevatorStatus(Enum):
    WORKING = "working"
    BROKEN = "broken"
    UNKNOWN = "unknown"

class DataSource(Enum):
    STREET_VIEW_AI = "street_view_ai"
    USER_REPORT = "user_report"
    TRANSIT_AUTHORITY = "transit_authority"
    SOCIAL_MEDIA = "social_media"

@dataclass
class ActiveIssue:
    issue_type: IssueType
    description: str
    confidence: float
    reported_at: datetime
    expires_at: datetime
    report_ids: List[str]
```

## Data Models

### Database Schema

**PostgreSQL Tables:**

```sql
-- Transit stops with geospatial indexing
CREATE TABLE stops (
    stop_id VARCHAR(255) PRIMARY KEY,
    stop_name VARCHAR(255) NOT NULL,
    location GEOGRAPHY(POINT, 4326) NOT NULL,
    parent_station VARCHAR(255),
    stop_type VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_stops_location ON stops USING GIST(location);

-- Accessibility profiles
CREATE TABLE accessibility_profiles (
    profile_id SERIAL PRIMARY KEY,
    stop_id VARCHAR(255) REFERENCES stops(stop_id),
    curb_cut_present BOOLEAN,
    curb_cut_confidence FLOAT,
    sidewalk_width_meters FLOAT,
    sidewalk_confidence FLOAT,
    has_bench BOOLEAN,
    bench_confidence FLOAT,
    has_shelter BOOLEAN,
    shelter_confidence FLOAT,
    has_elevator BOOLEAN,
    elevator_status VARCHAR(50),
    elevator_confidence FLOAT,
    data_source VARCHAR(50),
    last_updated TIMESTAMP DEFAULT NOW(),
    UNIQUE(stop_id)
);

CREATE INDEX idx_profiles_stop ON accessibility_profiles(stop_id);

-- User reports
CREATE TABLE reports (
    report_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR(255) NOT NULL,
    stop_id VARCHAR(255) REFERENCES stops(stop_id),
    issue_type VARCHAR(50) NOT NULL,
    description TEXT,
    location GEOGRAPHY(POINT, 4326),
    verification_status VARCHAR(50) DEFAULT 'pending',
    confidence_score FLOAT DEFAULT 0.0,
    created_at TIMESTAMP DEFAULT NOW(),
    verified_at TIMESTAMP,
    expires_at TIMESTAMP
);

CREATE INDEX idx_reports_stop ON reports(stop_id);
CREATE INDEX idx_reports_status ON reports(verification_status);
CREATE INDEX idx_reports_expires ON reports(expires_at);

-- Report photos
CREATE TABLE report_photos (
    photo_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    report_id UUID REFERENCES reports(report_id) ON DELETE CASCADE,
    photo_url TEXT NOT NULL,
    uploaded_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_photos_report ON report_photos(report_id);

-- Active accessibility issues
CREATE TABLE active_issues (
    issue_id SERIAL PRIMARY KEY,
    stop_id VARCHAR(255) REFERENCES stops(stop_id),
    issue_type VARCHAR(50) NOT NULL,
    description TEXT,
    confidence FLOAT NOT NULL,
    reported_at TIMESTAMP NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    report_ids UUID[] NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_issues_stop ON active_issues(stop_id);
CREATE INDEX idx_issues_expires ON active_issues(expires_at);

-- Profile change history
CREATE TABLE profile_changes (
    change_id SERIAL PRIMARY KEY,
    stop_id VARCHAR(255) REFERENCES stops(stop_id),
    field_name VARCHAR(100) NOT NULL,
    old_value TEXT,
    new_value TEXT,
    confidence FLOAT,
    data_source VARCHAR(50),
    changed_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_changes_stop ON profile_changes(stop_id);
CREATE INDEX idx_changes_time ON profile_changes(changed_at);
```

**Redis Cache Structure:**

```python
# Cache keys and TTL
CACHE_KEYS = {
    "profile:{stop_id}": 300,  # 5 minutes
    "nearby:{lat}:{lon}:{radius}": 60,  # 1 minute
    "route:{origin}:{dest}:{hash}": 180,  # 3 minutes
    "reports:{stop_id}": 120,  # 2 minutes
}

# Cached data structures
@dataclass
class CachedProfile:
    """Serialized accessibility profile for Redis."""
    stop_id: str
    profile_json: str  # JSON-serialized AccessibilityProfile
    cached_at: float  # Unix timestamp
```

### API Request/Response Models

```python
# Report submission
class ReportSubmissionRequest(BaseModel):
    stop_id: str
    issue_type: IssueType
    description: Optional[str] = None
    latitude: float
    longitude: float
    photos: List[UploadFile]

class ReportSubmissionResponse(BaseModel):
    report_id: str
    status: str
    message: str
    estimated_verification_minutes: int

# Route planning
class RoutePlanRequest(BaseModel):
    origin_lat: float
    origin_lon: float
    dest_lat: float
    dest_lon: float
    accessible_only: bool = False
    departure_time: datetime
    requirements: AccessibilityRequirements

class RoutePlanResponse(BaseModel):
    routes: List[RouteDetail]
    query_time_ms: int

class RouteDetail(BaseModel):
    route_id: str
    duration_minutes: int
    distance_km: float
    accessibility_confidence: float
    stops: List[StopDetail]
    warnings: List[AccessibilityWarning]

class StopDetail(BaseModel):
    stop_id: str
    stop_name: str
    latitude: float
    longitude: float
    accessibility_status: str
    confidence: float
    active_issues: List[str]

# Profile query
class ProfileQueryRequest(BaseModel):
    stop_id: Optional[str] = None
    latitude: Optional[float] = None
    longitude: Optional[float] = None
    radius_meters: Optional[float] = 500

class ProfileQueryResponse(BaseModel):
    profiles: List[AccessibilityProfileDetail]
    count: int

class AccessibilityProfileDetail(BaseModel):
    stop_id: str
    stop_name: str
    latitude: float
    longitude: float
    features: Dict[str, Any]
    confidence_scores: Dict[str, float]
    active_issues: List[ActiveIssueDetail]
    last_updated: datetime
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified several opportunities to consolidate redundant properties:

**Consolidations Made:**
- Combined multiple "SHALL detect X feature" criteria (8.1-8.7) into a single comprehensive feature detection property
- Merged report acceptance criteria (2.1, 2.4) into one property about valid report acceptance
- Combined re-validation checks (6.2-6.4) into a single multi-source re-validation property
- Consolidated API endpoint existence checks (11.1-11.4) into example tests rather than separate properties
- Merged profile field requirements (5.1, 7.6) into a single profile completeness property

**Properties Retained:**
- Each property provides unique validation value
- No logical redundancy where one property implies another
- Properties cover different aspects of system behavior

### Core Properties

**Property 1: Street View Image Fetching Completeness**

*For any* transit network with N stops, when the system initializes, the Street_View_Analyzer should attempt to fetch Street View images for all N stops.

**Validates: Requirements 1.1**

**Property 2: Feature Detection Completeness**

*For any* Street View image, the Street_View_Analyzer should produce detection results for all required accessibility features (curb cuts, sidewalk width, benches, shelters, obstructions, elevators, signage text) with associated confidence scores.

**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7**

**Property 3: Profile Creation from Features**

*For any* set of detected accessibility features, the Street_View_Analyzer should create a valid Accessibility_Profile containing all detected features and their confidence scores.

**Validates: Requirements 1.3**

**Property 4: Profile Storage Round-Trip**

*For any* created Accessibility_Profile, storing it in the database and then retrieving it should return an equivalent profile with timestamp and source attribution preserved.

**Validates: Requirements 1.4, 5.5**

**Property 5: Valid Report Acceptance**

*For any* user report with valid fields (stop_id, issue_type, location, optional description, optional photos), the system should accept the report, assign it a unique ID, timestamp it, and associate it with the specified transit stop.

**Validates: Requirements 2.1, 2.2, 2.4**

**Property 6: Report Photo Round-Trip**

*For any* report submitted with photos, retrieving the report by ID should return all associated photos with their URLs intact.

**Validates: Requirements 2.3**

**Property 7: Report Verification Queue**

*For any* received report, it should enter the verification queue and the associated Accessibility_Profile should not be updated until verification completes with confidence above threshold.

**Validates: Requirements 2.5, 3.6**

**Property 8: Multi-Source Verification Execution**

*For any* report queued for verification, the Report_Verifier should execute all verification steps: photo analysis, social media scanning, transit authority checking, and crowd consensus analysis, producing a combined confidence score.

**Validates: Requirements 3.1, 3.2, 3.3, 3.5**

**Property 9: Crowd Consensus Increases Confidence**

*For any* location and issue type, if N users report the same issue, the confidence score should be higher than if N-1 users reported it (monotonic increase with crowd size).

**Validates: Requirements 3.4**

**Property 10: Failed Verification Preserves Profile**

*For any* report that fails verification (confidence below threshold), the report should be marked as unverified and the Accessibility_Profile should remain unchanged from its pre-verification state.

**Validates: Requirements 3.7**

**Property 11: Accessible-Only Mode Filters Issues**

*For any* route query with "Accessible Only" mode enabled, all returned routes should contain only stops without active accessibility issues.

**Validates: Requirements 4.1**

**Property 12: Route Requirements Satisfaction**

*For any* route query with specific accessibility requirements (e.g., requires_elevator=true), all stops in all returned routes should satisfy those requirements according to their Accessibility_Profiles.

**Validates: Requirements 4.2**

**Property 13: Route Ranking Order**

*For any* set of accessible routes, they should be ordered such that for consecutive routes R[i] and R[i+1], R[i] has a higher or equal combined score (confidence * 0.5 + time_factor * 0.3 + comfort * 0.2) than R[i+1].

**Validates: Requirements 4.3**

**Property 14: Route Confidence Display**

*For any* route returned by the system, it should include an accessibility confidence score calculated as the minimum confidence across all stops in the route.

**Validates: Requirements 4.4**

**Property 15: Route Warnings for Recent Reports**

*For any* route containing stops with reports created within the last 48 hours, the route should include warnings with the report details.

**Validates: Requirements 4.5**

**Property 16: Alternative Route Provision**

*For any* route query where the fastest route is inaccessible (contains stops with active issues or unmet requirements), at least one alternative accessible route should be provided if any accessible path exists.

**Validates: Requirements 4.6**

**Property 17: Profile Completeness**

*For any* stored Accessibility_Profile, it should contain all required fields: curb cut status, sidewalk width, bench availability, shelter availability, obstruction status, elevator status, each with confidence scores, timestamp, and source attribution.

**Validates: Requirements 5.1, 5.2, 7.6**

**Property 18: Conflict Resolution Prioritization**

*For any* two conflicting pieces of accessibility data for the same stop and feature, the system should select the data with higher recency (if difference > 7 days) or higher confidence (if difference > 0.2) or higher source priority (transit authority > verified reports > AI vision).

**Validates: Requirements 5.3**

**Property 19: Profile Change History**

*For any* update to an Accessibility_Profile, a historical record should be created containing the field name, old value, new value, confidence, data source, and timestamp.

**Validates: Requirements 5.4**

**Property 20: Re-Validation Timer Setting**

*For any* verified report with issue_type in {BROKEN_ELEVATOR, CONSTRUCTION, BLOCKED_PATH, TEMPORARY_OBSTRUCTION}, the Re_Validation_System should set an expiration timer for 48 hours from verification time.

**Validates: Requirements 6.1**

**Property 21: Re-Validation Multi-Source Check**

*For any* expired report, the Re_Validation_System should perform all re-validation checks: social media scanning, transit authority checking, and new user report analysis, producing a RevalidationResult.

**Validates: Requirements 6.2, 6.3, 6.4**

**Property 22: Re-Validation Resolution Updates Profile**

*For any* re-validation that finds evidence of issue resolution (confidence > 0.7), the system should update the Accessibility_Profile to remove the active issue.

**Validates: Requirements 6.5**

**Property 23: Re-Validation Persistence Extends Timer**

*For any* re-validation that finds evidence the issue persists (confidence > 0.7), the system should extend the expiration timer by another 48 hours.

**Validates: Requirements 6.6**

**Property 24: Re-Validation Inconclusive Reduces Confidence**

*For any* re-validation that is inconclusive (confidence < 0.5), the system should reduce the issue's confidence score by at least 20% and extend the timer by 24 hours.

**Validates: Requirements 6.7**

**Property 25: Multi-Source Conflict Resolution**

*For any* set of conflicting accessibility data from different sources (Street View, social media, transit authority, user reports), the system should apply Multi_Source_Verification to determine the most reliable information based on source priority and confidence.

**Validates: Requirements 7.5**

**Property 26: Cache Invalidation on Update**

*For any* Accessibility_Profile update, if the profile was cached in Redis, the cache entry should be invalidated (deleted or marked stale) immediately after the database update.

**Validates: Requirements 10.4**

**Property 27: Report Persistence Round-Trip**

*For any* submitted User_Report with photos, storing it in the database and then retrieving it by report_id should return an equivalent report with all fields and photo URLs intact.

**Validates: Requirements 10.5**

**Property 28: API Authentication and Rate Limiting**

*For any* API request, the system should verify authentication credentials and apply rate limiting rules before processing the request.

**Validates: Requirements 11.5**

**Property 29: API Error Response Format**

*For any* API error condition (invalid input, not found, server error), the system should return a response with an appropriate HTTP status code (4xx or 5xx) and a descriptive error message in the response body.

**Validates: Requirements 11.6**

**Property 30: API Request Logging**

*For any* API request received, the system should create a log entry containing at minimum: timestamp, endpoint, method, user_id (if authenticated), and response status code.

**Validates: Requirements 11.7**

**Property 31: Multi-Entrance Profile Independence**

*For any* transit station with multiple entrances, each entrance should have its own independent Accessibility_Profile with potentially different accessibility features and confidence scores.

**Validates: Requirements 12.1, 12.2**

**Property 32: Multi-Entrance Optimal Selection**

*For any* route through a station with multiple entrances, the Route_Planner should select the entrance with the highest accessibility confidence score that meets the user's requirements.

**Validates: Requirements 12.3**

**Property 33: Multi-Entrance Display Distinction**

*For any* station with multiple entrances displayed in the UI, each entrance should be visually distinguishable with separate accessibility status indicators.

**Validates: Requirements 12.4**

**Property 34: Multi-Entrance Report Specificity**

*For any* user report at a station with multiple entrances, the report should be associated with a specific entrance_id, not just the station_id.

**Validates: Requirements 12.5**

**Property 35: Stop Tap Profile Display**

*For any* transit stop tapped in the UI, the system should display the complete Accessibility_Profile including all detected features, confidence scores, and recent reports (within 7 days).

**Validates: Requirements 9.2**

**Property 36: Route Display Accessibility Indicators**

*For any* route displayed in the UI, each stop in the route should have a visual accessibility status indicator based on its Accessibility_Profile and active issues.

**Validates: Requirements 9.4**

**Property 37: Report Submission Confirmation**

*For any* user report submission, the system should return an immediate response containing: confirmation of receipt, unique report_id, and estimated verification time in minutes.

**Validates: Requirements 9.6**

## Error Handling

### Error Categories and Strategies

**1. External API Failures**

*Scenario:* Google Street View API, social media APIs, or transit authority APIs are unavailable or return errors.

*Strategy:*
- Implement exponential backoff retry logic (3 attempts with 1s, 2s, 4s delays)
- Cache last successful responses with TTL
- Degrade gracefully: continue with available data sources
- Log failures for monitoring and alerting
- Return partial results with reduced confidence scores

```python
async def fetch_with_retry(
    api_call: Callable,
    max_retries: int = 3,
    base_delay: float = 1.0
) -> Optional[Response]:
    """Retry API calls with exponential backoff."""
    for attempt in range(max_retries):
        try:
            return await api_call()
        except APIError as e:
            if attempt == max_retries - 1:
                logger.error(f"API call failed after {max_retries} attempts: {e}")
                return None
            delay = base_delay * (2 ** attempt)
            await asyncio.sleep(delay)
    return None
```

**2. Computer Vision Model Failures**

*Scenario:* Vision models fail to load, produce errors, or return low-confidence results.

*Strategy:*
- Validate model outputs for expected format and ranges
- Set minimum confidence thresholds (0.3 for initial detection)
- Fall back to "unknown" status rather than failing completely
- Flag low-confidence detections for manual review
- Maintain model version tracking for debugging

```python
def validate_detection_result(result: DetectionResult) -> bool:
    """Validate computer vision model output."""
    if result.confidence < 0.0 or result.confidence > 1.0:
        logger.warning(f"Invalid confidence score: {result.confidence}")
        return False
    if result.bounding_box and not result.bounding_box.is_valid():
        logger.warning(f"Invalid bounding box: {result.bounding_box}")
        return False
    return True
```

**3. Database Failures**

*Scenario:* PostgreSQL connection lost, query timeout, or constraint violations.

*Strategy:*
- Use connection pooling with health checks
- Implement database transaction rollback on errors
- Retry transient failures (connection errors, timeouts)
- Return cached data when database is unavailable
- Queue writes for later processing if database is down

```python
async def execute_with_transaction(
    db: Database,
    operations: List[Callable]
) -> bool:
    """Execute operations in a transaction with rollback on error."""
    async with db.transaction():
        try:
            for operation in operations:
                await operation()
            return True
        except DatabaseError as e:
            logger.error(f"Transaction failed, rolling back: {e}")
            raise  # Transaction will auto-rollback
```

**4. Invalid User Input**

*Scenario:* User submits malformed data, invalid coordinates, or missing required fields.

*Strategy:*
- Validate all inputs using Pydantic models
- Return 400 Bad Request with specific error messages
- Sanitize inputs to prevent injection attacks
- Provide clear error messages indicating what's wrong

```python
class ReportSubmissionRequest(BaseModel):
    stop_id: str = Field(..., min_length=1, max_length=255)
    issue_type: IssueType
    description: Optional[str] = Field(None, max_length=1000)
    latitude: float = Field(..., ge=-90, le=90)
    longitude: float = Field(..., ge=-180, le=180)
    
    @validator('stop_id')
    def validate_stop_id(cls, v):
        if not v.strip():
            raise ValueError('stop_id cannot be empty')
        return v.strip()
```

**5. Photo Upload Failures**

*Scenario:* Photo upload to S3 fails, file too large, or unsupported format.

*Strategy:*
- Validate file size (max 10MB) and format (JPEG, PNG) before upload
- Use multipart upload for large files
- Retry failed uploads with exponential backoff
- Store report even if photo upload fails (mark photos as "upload_failed")
- Provide user feedback about upload status

```python
async def upload_photo(
    file: UploadFile,
    report_id: str
) -> Optional[str]:
    """Upload photo to S3 with validation and retry."""
    # Validate file size
    if file.size > 10 * 1024 * 1024:  # 10MB
        raise ValueError("File too large (max 10MB)")
    
    # Validate file type
    if file.content_type not in ['image/jpeg', 'image/png']:
        raise ValueError("Unsupported file type (use JPEG or PNG)")
    
    # Upload with retry
    for attempt in range(3):
        try:
            url = await s3_client.upload(file, f"reports/{report_id}/{file.filename}")
            return url
        except S3Error as e:
            if attempt == 2:
                logger.error(f"Photo upload failed: {e}")
                return None
            await asyncio.sleep(2 ** attempt)
```

**6. Verification Timeout**

*Scenario:* Report verification takes too long due to slow external APIs.

*Strategy:*
- Set timeout limits for each verification step (30s per API call)
- Run verification steps in parallel where possible
- Mark reports as "pending" if verification times out
- Continue verification in background, update when complete
- Notify user of extended verification time

```python
async def verify_report_with_timeout(
    report: Report,
    timeout_seconds: int = 120
) -> VerificationResult:
    """Verify report with overall timeout."""
    try:
        return await asyncio.wait_for(
            verify_report(report),
            timeout=timeout_seconds
        )
    except asyncio.TimeoutError:
        logger.warning(f"Verification timeout for report {report.report_id}")
        return VerificationResult(
            verified=False,
            confidence_score=0.0,
            status=VerificationStatus.NEEDS_MORE_DATA
        )
```

**7. Routing Failures**

*Scenario:* OpenTripPlanner returns no routes, or all routes are inaccessible.

*Strategy:*
- Return clear message when no accessible routes exist
- Suggest nearest accessible stops as alternatives
- Provide option to view inaccessible routes with warnings
- Cache routing results to reduce load on routing engine
- Fall back to direct distance calculation if routing fails

```python
async def plan_accessible_route(
    origin: GeoPoint,
    destination: GeoPoint,
    requirements: AccessibilityRequirements
) -> RoutePlanResponse:
    """Plan route with fallback strategies."""
    # Try accessible-only routing
    routes = await route_planner.plan(origin, destination, accessible_only=True)
    
    if not routes:
        # Find nearest accessible stops
        nearest_origin = await find_nearest_accessible_stop(origin, requirements)
        nearest_dest = await find_nearest_accessible_stop(destination, requirements)
        
        return RoutePlanResponse(
            routes=[],
            message="No fully accessible route found",
            suggestions=[
                f"Nearest accessible stop to origin: {nearest_origin.name}",
                f"Nearest accessible stop to destination: {nearest_dest.name}"
            ]
        )
    
    return RoutePlanResponse(routes=routes)
```

**8. Cache Inconsistency**

*Scenario:* Redis cache contains stale data after database update.

*Strategy:*
- Invalidate cache immediately after database writes
- Use cache-aside pattern (check cache, fall back to database)
- Set reasonable TTLs on all cached data (5 minutes max)
- Implement cache warming for frequently accessed data
- Monitor cache hit rates and invalidation patterns

```python
async def update_profile_with_cache_invalidation(
    stop_id: str,
    updates: ProfileUpdate
) -> AccessibilityProfile:
    """Update profile and invalidate cache atomically."""
    # Update database
    profile = await db.update_profile(stop_id, updates)
    
    # Invalidate cache
    cache_key = f"profile:{stop_id}"
    await redis.delete(cache_key)
    
    # Also invalidate nearby queries that might include this stop
    await redis.delete_pattern(f"nearby:*")
    
    return profile
```

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, null handling)
- Error conditions (invalid inputs, API failures, timeouts)
- Integration points between components
- API endpoint existence and basic functionality

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must be preserved across operations
- Round-trip properties (serialize/deserialize, store/retrieve)
- Metamorphic properties (relationships between inputs/outputs)

### Property-Based Testing Configuration

**Framework:** Hypothesis (Python)

**Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with feature name and property number
- Tag format: `# Feature: public-transit-accessibility-guide, Property N: [property text]`

**Example Property Test:**

```python
from hypothesis import given, strategies as st
import pytest

# Feature: public-transit-accessibility-guide, Property 4: Profile Storage Round-Trip
@given(
    stop_id=st.text(min_size=1, max_size=255),
    curb_cut=st.booleans(),
    confidence=st.floats(min_value=0.0, max_value=1.0),
    sidewalk_width=st.floats(min_value=0.5, max_value=5.0)
)
@pytest.mark.property_test
async def test_profile_storage_round_trip(
    stop_id: str,
    curb_cut: bool,
    confidence: float,
    sidewalk_width: float
):
    """
    Property 4: For any created Accessibility_Profile, storing it in the 
    database and then retrieving it should return an equivalent profile.
    """
    # Create profile
    profile = AccessibilityProfile(
        stop_id=stop_id,
        curb_cut_present=curb_cut,
        curb_cut_confidence=confidence,
        sidewalk_width_meters=sidewalk_width,
        data_source=DataSource.STREET_VIEW_AI
    )
    
    # Store in database
    await profile_service.store_profile(profile)
    
    # Retrieve from database
    retrieved = await profile_service.get_profile(stop_id)
    
    # Assert equivalence
    assert retrieved.stop_id == profile.stop_id
    assert retrieved.curb_cut_present == profile.curb_cut_present
    assert abs(retrieved.curb_cut_confidence - profile.curb_cut_confidence) < 0.001
    assert abs(retrieved.sidewalk_width_meters - profile.sidewalk_width_meters) < 0.001
    assert retrieved.data_source == profile.data_source
    assert retrieved.last_updated is not None  # Timestamp added
```

### Unit Testing Strategy

**Test Organization:**
- One test file per service/component
- Group related tests using test classes
- Use fixtures for common setup (database, mock APIs)
- Mock external dependencies (APIs, S3, Redis)

**Coverage Targets:**
- Minimum 80% code coverage
- 100% coverage for critical paths (verification, routing, profile updates)
- All error handling paths tested

**Example Unit Tests:**

```python
import pytest
from unittest.mock import Mock, AsyncMock

class TestReportService:
    """Unit tests for Report Service."""
    
    @pytest.fixture
    async def report_service(self):
        """Create report service with mocked dependencies."""
        db = AsyncMock()
        s3 = AsyncMock()
        return ReportService(db=db, s3=s3)
    
    async def test_submit_report_with_photos(self, report_service):
        """Test submitting a report with photo attachments."""
        # Arrange
        photos = [Mock(filename="test.jpg", size=1024)]
        
        # Act
        report = await report_service.submit_report(
            user_id="user123",
            stop_id="stop456",
            issue_type=IssueType.BROKEN_ELEVATOR,
            description="Elevator out of service",
            photos=photos,
            location=GeoPoint(lat=40.7, lon=-74.0)
        )
        
        # Assert
        assert report.report_id is not None
        assert report.user_id == "user123"
        assert report.stop_id == "stop456"
        assert report.issue_type == IssueType.BROKEN_ELEVATOR
        assert len(report.photo_urls) == 1
        assert report.verification_status == VerificationStatus.PENDING
    
    async def test_submit_report_invalid_location(self, report_service):
        """Test that invalid coordinates are rejected."""
        # Act & Assert
        with pytest.raises(ValueError, match="Invalid latitude"):
            await report_service.submit_report(
                user_id="user123",
                stop_id="stop456",
                issue_type=IssueType.CONSTRUCTION,
                description="",
                photos=[],
                location=GeoPoint(lat=91.0, lon=-74.0)  # Invalid latitude
            )
    
    async def test_get_reports_for_stop_verified_only(self, report_service):
        """Test retrieving only verified reports for a stop."""
        # Arrange
        stop_id = "stop789"
        report_service.db.query_reports.return_value = [
            Mock(verification_status=VerificationStatus.VERIFIED),
            Mock(verification_status=VerificationStatus.VERIFIED)
        ]
        
        # Act
        reports = await report_service.get_reports_for_stop(
            stop_id=stop_id,
            since=datetime.now() - timedelta(days=7),
            verified_only=True
        )
        
        # Assert
        assert len(reports) == 2
        assert all(r.verification_status == VerificationStatus.VERIFIED for r in reports)
```

### Integration Testing

**Scope:**
- End-to-end API tests using TestClient
- Database integration tests with test database
- External API integration tests with mock servers
- Cache integration tests with test Redis instance

**Example Integration Test:**

```python
from fastapi.testclient import TestClient
import pytest

@pytest.fixture
def client():
    """Create test client with test database."""
    app = create_app(test_mode=True)
    return TestClient(app)

def test_submit_and_verify_report_flow(client):
    """Integration test for complete report submission and verification flow."""
    # Submit report
    response = client.post(
        "/api/reports",
        json={
            "stop_id": "stop123",
            "issue_type": "broken_elevator",
            "description": "Elevator not working",
            "latitude": 40.7,
            "longitude": -74.0
        },
        files={"photos": ("test.jpg", b"fake image data", "image/jpeg")}
    )
    assert response.status_code == 201
    report_id = response.json()["report_id"]
    
    # Check report status (should be pending)
    response = client.get(f"/api/reports/{report_id}/status")
    assert response.status_code == 200
    assert response.json()["verification_status"] == "pending"
    
    # Trigger verification (in real system this is async)
    response = client.post(f"/api/reports/{report_id}/verify")
    assert response.status_code == 200
    
    # Check updated status
    response = client.get(f"/api/reports/{report_id}/status")
    assert response.status_code == 200
    assert response.json()["verification_status"] in ["verified", "rejected"]
```

### Performance Testing

**Targets:**
- API response time: < 200ms for 95th percentile
- Database queries: < 50ms for profile lookups
- Cache hit rate: > 80% for frequently accessed data
- Routing calculation: < 2s for complex multi-leg routes
- Image analysis: < 5s per stop (4 images)

**Tools:**
- Locust for load testing
- pytest-benchmark for micro-benchmarks
- PostgreSQL EXPLAIN ANALYZE for query optimization

### Test Data Generation

**Strategies:**
- Use Hypothesis strategies for property tests
- Create realistic test fixtures for unit tests
- Use factory pattern for test data creation
- Maintain seed data for integration tests

```python
from hypothesis import strategies as st

# Custom strategies for domain objects
@st.composite
def accessibility_profile_strategy(draw):
    """Generate random but valid accessibility profiles."""
    return AccessibilityProfile(
        stop_id=draw(st.text(min_size=1, max_size=50)),
        curb_cut_present=draw(st.booleans()),
        curb_cut_confidence=draw(st.floats(min_value=0.0, max_value=1.0)),
        sidewalk_width_meters=draw(st.floats(min_value=0.5, max_value=5.0)),
        has_bench=draw(st.booleans()),
        has_shelter=draw(st.booleans()),
        has_elevator=draw(st.booleans()),
        elevator_status=draw(st.sampled_from(ElevatorStatus)),
        data_source=draw(st.sampled_from(DataSource))
    )
```

