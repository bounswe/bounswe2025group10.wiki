
# Customer Milestone 3 Report of CMPE 451 Fall 2025

Deliverable

Status

**Report Date**

21.12.2025, 17:00

**Group Number**

[Insert Group Number]

## 1. Weekly Reports and Meeting Notes

-   **Weekly Reports:** [Link to weekly reports]
-   **Meeting Notes:** [Link to meeting notes]

----------

## 2. Project Documentation

-   **Final SRS:** [Link to updated SRS v1.0.0]
-   **Final Design:** [Link to updated UML Diagrams]
-   **API Documentation:** [Link to Swagger/OpenAPI]
-   **Deployed Web App:** [Link]
-   **Mobile Release:** [Link to GitHub Release with .apk]

----------

## 3. Project Review

### Executive Summary

1.  **Project Status Summary:**
2.  **Deliverable Status:**
3.  **Final Release Notes:**
4.  **Process Improvements:**
5.  **Final Milestone Demo Reflections:**
6.  **What Could Have Been Done Differently:**

----------

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

Team Member

Contributions (Summary)

Major PRs/Issues

**[Name]**

[Summary]

[Link #1], [Link #2]

**[Name]**

[Summary]

[Link #1], [Link #2]

### 4.2 Status of Requirements

-   **Completed:** 1.1.1, 1.1.2, 1.1.3,  1.2.1, 1.2.2, 1.2.3, 1.2.6, 1.2.8,  1.3.1, 1.3.2, 1.3.3, 1.3.4, 1.3.5, 1.3.6, 1.3.7,  1.4.1,1.4.2, 1.4.3, 1.4.4, 1.4.5, 1.4.6, 1.4.7, 1.4.8, 1.4.9, 1.4.10, 1.4.11, 1.5.1, 1.5.2, 1.5.3, 1.5.5, 1.6.1, 1.6.2, 1.7.1, 1.7.2, 1.8.1, 1.8.2, 1.8.3, 1.9.1, 1.9.2, 1.9.3, 1.10.1, 1.10.2, 1.11.1, 1.11.2, 1.11.3, 1.11.4, 1.11.5, 1.11.6, 1.11.7, 1.11.8, 2.2.1, 2.2.2, 2.2.3, 2.2.4, 2.2.5, 2.2.10, 2.2.12, 2.4.1, 2.4.2, 2.4.3, 2.4.4, 2.4.5, 2.5.1, 2.5.2, 2.5.3, 2.6.1, 2.6.2, 2.6.3, 2.6.4
-   **In Progress:** 1.2.4, 1.2.5, 1.2.7, 1.3.4, 1.4.3, 1.4.8, 1.5.4, 1.6.3, 1.9.4, 1.10.2, 2.1.1, 2.1.2, 2.1.3, 2.1.4, 2.2.6, 2.2.7, 2.2.8, 2.2.9, 2.2.11, 2.3.1, 2.3.2, 2.3.3, 2.3.4, 2.3.5, 2.5.4, 2.6.
-   **Not Started:** None

### 4.3 API Endpoints

#### API Documentation

-   [API Documentation](https://zerowaste.ink/api/docs/#/)

#### Sample Usage Scenarios


##### Scenario 1: Log Waste
-   **Endpoint:** `POST /api/waste/`
-   **Scenario Description:** A user logs a new waste entry specifying the waste type and quantity.
-   **The Request:**
    ```
    curl -X POST "https://zerowaste.ink/api/waste/" \
      -H "Authorization: Bearer <token>" \
      -H "Content-Type: application/json" \
      -d '{
        "waste_type": "PLASTIC",
        "total_amount": 2.5
      }'
    ```
-   **The Response:**
    ```
    {
    "message": "Waste recorded successfully",
    "data": {
        "id": 1529,
        "type": "OIL&FATS",
        "amount": 500.0,
        "date": "2025-12-20T18:41:15.012163Z"
    }
}
    ```

##### Scenario 2: Get Posts

-   **Endpoint:** `GET /api/posts/all`
-   **Scenario Description:** Retrieve all posts ordered by most recent first with pagination support. Supports `page` and `page_size` query parameters.
-   **The Request:**
    ```
    curl -X GET "https://zerowaste.ink/api/posts/all?page=1&page_size=60" \
      -H "Authorization: Bearer <token>" \
      -H "Content-Type: application/json"
    ```
-   **The Response:**
    ```
    {
      "count": 150,
      "next": "https://zerowaste.ink/api/posts/all?page=2&page_size=60",
      "previous": null,
      "results": [
        {
          "id": 10,
          "text": "Latest post about recycling",
          "image": "posts/3/post_20251122_143000.jpg",
          "image_url": "https://zerowaste.ink/media/posts/3/post_20251122_143000.jpg",
          "date": "2025-11-22T14:30:00Z",
          "creator": 3,
          "creator_username": "john_doe",
          "creator_profile_image": "/media/users/john_doe.jpg",
          "like_count": 15,
          "dislike_count": 2,
          "is_saved": false,
          "is_user_liked": false,
          "is_user_disliked": false
        }
      ]
    }
    ```

##### Scenario 3: Get Badges

-   **Endpoint:** `GET /api/badges/summary/{user_id}/`
-   **Scenario Description:** Get a complete summary of a user's badges including earned badges organized by category and progress towards next badges.
-   **The Request:**
    ```
    curl -X GET "https://zerowaste.ink/api/badges/summary/42/" \
      -H "Authorization: Bearer <token>" \
      -H "Content-Type: application/json"
    ```
-   **The Response:**
    ```
    {
      "user_id": 42,
      "username": "john_doe",
      "total_badges": 7,
      "badges_by_category": {
        "PLASTIC": [
          {
            "id": 1,
            "category": "PLASTIC",
            "level": 2,
            "criteria_value": 10.0,
            "earned_at": "2025-11-22T14:30:00Z"
          }
        ]
      },
      "progress": {
        "PLASTIC": {
          "current_value": 7.5,
          "required_value": 10.0,
          "percentage": 75.0,
          "next_badge": {
            "id": 2,
            "category": "PLASTIC",
            "level": 3
          },
          "all_earned": false
        }
      }
    }
    ```
    

    

### 4.4 User Interface / User Experience

#### Artifacts

-   **Link to Frontend Code:** [Link]
-   **Screenshots:**
    -   [Link] & [Description]
    -   [Link] & [Description]

#### UX & Accessibility Analysis (New Work Only)

-   **Accessibility & Inclusivity:**
-   **Ethical Considerations:**

### 4.5 Utilized Standards

#### Compliance Summary

#### Deep Dive (New Implementations)

**Standard:**

-   **Evidence:**
-   **Reasoning:**

### 4.6 Testing & Quality Assurance

#### Test Execution Reports

-   **Backend API:** [Link to HTML Report] | [Link to XML]
-   **Web App:** [Link to HTML Report] | [Link to XML]
-   **Mobile App:** [Link to HTML Report] | [Link to XML]

#### New Test Evidence

-   **Integration Tests:** [Link to source code]
-   **End-to-end (E2E) Tests:** [Link to source code]
-   **UI/UX Tests:** [Link to source code]

#### Impact Analysis

-   **Coverage:**
-   **Bug Detection:** 1.  
    2.
-   **Readiness:**

----------

## 5. Individual Contributions

### [Member Name] ([Subgroup])

1.  **Responsibilities:**
    
2.  **Main Contributions:**
    
3.  **Significant Issues (Top 3 per category):**
    
    -   **Code-Related:**
        -   [Issue #ID]: [Brief explanation]
        -   [Issue #ID]: [Brief explanation]
    -   **Non-Code-Related:**
        -   [Issue #ID]: [Brief explanation]
4.  **Pull Requests:**
    
    -   [PR #ID]: [Description] - [Conflict Resolution if applicable]
5.  **Additional Information:**
    

----------

## 6. Final Software Release & Setup

-   **Release Tag:** `customer-milestone-3_cmpe451-fall2025`
-   **Live Deployment:** [URL]
-   **README Instructions:** [Link to README.md]
-   **Docker Setup:** [Link to docker-compose.yml]
-   **Mobile APK:** [Link to release asset]