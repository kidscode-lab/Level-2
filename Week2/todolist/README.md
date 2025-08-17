# Task Management App

A simple Flask-based task management application designed for classroom use, allowing students to manage their tasks with due dates and completion tracking.

## Features

- 📝 Add tasks with optional due dates
- ✅ Mark tasks as complete
- 🗑️ Delete tasks
- 👥 Multi-class and multi-student support
- 🔒 Optional API key protection for write operations
- 🌐 Both web interface and REST API
- 📱 CORS-enabled for frontend integrations

## Quick Start

### Prerequisites

- Python 3.7+
- Flask
- flask-cors

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd task-management-app
```

2. Install dependencies:

```bash
pip install flask flask-cors
```

3. Run the application:

```bash
python app.py
```

The app will be available at `http://127.0.0.1:5055`

## Configuration

### Environment Variables

- `PORT`: Server port (default: 5055)
- `API_KEY`: Optional API key for protecting write operations

### Setting API Key

For production deployment:

```bash
export API_KEY="your-secure-api-key"
```

## Usage

### Web Interface

Navigate to `http://127.0.0.1:5055` to access the web interface where you can:

- View all tasks for a student
- Add new tasks with due dates
- Mark tasks as complete
- Delete tasks

### URL Parameters

- `class_code`: Identifies the class/group (default: "demo")
- `student_id`: Identifies the student (default: "student1")

Example: `http://127.0.0.1:5055?class_code=7A&student_id=alice01`

## API Reference

### Base URL

```
http://127.0.0.1:5055/api
```

### Authentication

For write operations (POST, PATCH, DELETE), include the API key in headers:

```
X-API-Key: your-api-key
```

### Namespace Headers

Include class and student identification:

```
X-Class-Code: 7A
X-Student-Id: alice01
```

Or use query parameters:

```
?class_code=7A&student_id=alice01
```

### Endpoints

#### Health Check

```http
GET /api/health
```

**Response:**

```json
{ "ok": true }
```

#### List Tasks

```http
GET /api/tasks?class_code=7A&student_id=alice01
```

**Response:**

```json
[
  {
    "id": 1,
    "title": "Complete math homework",
    "due_date": "2024-01-15",
    "done": false
  }
]
```

#### Create Task

```http
POST /api/tasks
X-API-Key: your-api-key
X-Class-Code: 7A
X-Student-Id: alice01
Content-Type: application/json

{
  "title": "Study for science test",
  "due_date": "2024-01-20"
}
```

**Response:** `201 Created`

```json
{
  "id": 2,
  "title": "Study for science test",
  "due_date": "2024-01-20",
  "done": false
}
```

#### Update Task

```http
PATCH /api/tasks/1
X-API-Key: your-api-key
X-Class-Code: 7A
X-Student-Id: alice01
Content-Type: application/json

{
  "done": true
}
```

**Response:**

```json
{
  "id": 1,
  "title": "Complete math homework",
  "due_date": "2024-01-15",
  "done": true
}
```

#### Delete Task

```http
DELETE /api/tasks/1
X-API-Key: your-api-key
X-Class-Code: 7A
X-Student-Id: alice01
```

**Response:** `204 No Content`

## Project Structure

```
task-management-app/
├── app.py              # Main Flask application
├── storage.py          # JSON file storage helpers
├── templates/
│   └── index.html      # Web interface template
└── README.md
```

## Storage

The application uses a JSON file-based storage system implemented in `storage.py`. Tasks are organized by:

- Class code (e.g., "7A", "summer2025")
- Student ID (e.g., "alice01", "bob02")

## Error Handling

### HTTP Status Codes

- `200`: Success
- `201`: Created
- `204`: No Content (successful deletion)
- `400`: Bad Request (missing required fields)
- `401`: Unauthorized (invalid/missing API key)
- `404`: Not Found (task doesn't exist)

### Error Response Format

```json
{
  "error": "Description of the error"
}
```

## Development

### Local Development

1. Set debug mode (already enabled in the code):

```python
app.run(debug=True)
```

2. The application uses `use_reloader=False` to prevent issues with file watching.

### Adding Features

The modular structure makes it easy to extend:

- **Storage**: Modify `storage.py` to change data persistence
- **Routes**: Add new endpoints in `app.py`
- **Templates**: Update `templates/index.html` for UI changes

## Deployment

### Environment Setup

For production deployment (e.g., Azure, Heroku):

1. Set the `PORT` environment variable
2. Set the `API_KEY` environment variable
3. Ensure the storage directory is writable

### Example Azure Deployment

```bash
# Set environment variables in Azure App Service
API_KEY="your-production-api-key"
PORT="80"
```

## Security Considerations

- API key protection is only applied to write operations (POST, PATCH, DELETE)
- Read operations (GET) are open for classroom demonstrations
- CORS is enabled for all origins (adjust for production)
- Input validation is performed on required fields
