# Healthcare Booking Platform - API Documentation

## Base URL
```
http://localhost:5000/api
```

## Authentication

All protected endpoints require a JWT token in the Authorization header:
```
Authorization: Bearer <your-jwt-token>
```

## Authentication Endpoints

### Register User
```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1-555-0123",
  "role": "user" // user, clinic_admin, super_admin
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "_id": "60f7b3b3b3b3b3b3b3b3b3b3",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": "user"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### Login User
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "_id": "60f7b3b3b3b3b3b3b3b3b3b3",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": "user"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### Get Current User
```http
GET /auth/me
Authorization: Bearer <token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "_id": "60f7b3b3b3b3b3b3b3b3b3b3",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": "user",
      "managedClinic": "60f7b3b3b3b3b3b3b3b3b3b4"
    }
  }
}
```

## Clinic Endpoints

### Get All Clinics
```http
GET /clinics?page=1&limit=10&specialty=cardiology&location=downtown
```

**Query Parameters:**
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 10)
- `specialty`: Filter by medical specialty
- `location`: Filter by location
- `rating`: Filter by minimum rating
- `search`: Search in clinic name and description

**Response:**
```json
{
  "success": true,
  "data": {
    "clinics": [
      {
        "_id": "60f7b3b3b3b3b3b3b3b3b3b4",
        "clinicId": "CLN001",
        "name": "City Medical Center",
        "description": "Leading healthcare provider",
        "address": {
          "street": "123 Main St",
          "city": "Downtown",
          "state": "CA",
          "zipCode": "90210"
        },
        "rating": 4.8,
        "reviewCount": 120,
        "specialties": ["Cardiology", "Orthopedics"],
        "contact": {
          "phone": "+1-555-0123",
          "email": "info@citymedical.com"
        }
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 25,
      "pages": 3
    }
  }
}
```

### Get Clinic by ID
```http
GET /clinics/60f7b3b3b3b3b3b3b3b3b3b4
```

**Response:**
```json
{
  "success": true,
  "data": {
    "clinic": {
      "_id": "60f7b3b3b3b3b3b3b3b3b3b4",
      "clinicId": "CLN001",
      "name": "City Medical Center",
      "description": "Leading healthcare provider",
      "address": {
        "street": "123 Main St",
        "city": "Downtown",
        "state": "CA",
        "zipCode": "90210"
      },
      "location": {
        "type": "Point",
        "coordinates": [-118.2437, 34.0522]
      },
      "rating": 4.8,
      "reviewCount": 120,
      "specialties": ["Cardiology", "Orthopedics"],
      "services": [
        {
          "name": "General Consultation",
          "description": "Basic health checkup",
          "price": 100
        }
      ],
      "operatingHours": {
        "monday": { "open": "09:00", "close": "17:00" },
        "tuesday": { "open": "09:00", "close": "17:00" }
      },
      "contact": {
        "phone": "+1-555-0123",
        "email": "info@citymedical.com",
        "website": "https://citymedical.com"
      },
      "doctors": [
        {
          "_id": "60f7b3b3b3b3b3b3b3b3b3b5",
          "name": "Dr. John Smith",
          "specialty": "Cardiology"
        }
      ]
    }
  }
}
```

### Get Clinic by Clinic ID
```http
GET /clinics/by-id/CLN001
```

### Create Clinic (Super Admin Only)
```http
POST /clinics
Authorization: Bearer <super-admin-token>
Content-Type: application/json

{
  "name": "New Medical Center",
  "description": "Modern healthcare facility",
  "address": {
    "street": "456 Oak Ave",
    "city": "Midtown",
    "state": "CA",
    "zipCode": "90211"
  },
  "location": {
    "coordinates": [-118.2437, 34.0522]
  },
  "contact": {
    "phone": "+1-555-0456",
    "email": "info@newmedical.com"
  },
  "specialties": ["Dermatology", "Pediatrics"],
  "admin": "60f7b3b3b3b3b3b3b3b3b3b3"
}
```

### Update Clinic (Clinic Admin or Super Admin)
```http
PUT /clinics/60f7b3b3b3b3b3b3b3b3b3b4
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Updated Medical Center",
  "description": "Updated description",
  "specialties": ["Cardiology", "Orthopedics", "Neurology"]
}
```

### Delete Clinic (Super Admin Only)
```http
DELETE /clinics/60f7b3b3b3b3b3b3b3b3b3b4
Authorization: Bearer <super-admin-token>
```

## Doctor Endpoints

### Get All Doctors
```http
GET /doctors?clinic=60f7b3b3b3b3b3b3b3b3b3b4&specialty=cardiology
```

**Query Parameters:**
- `clinic`: Filter by clinic ID
- `specialty`: Filter by medical specialty
- `page`: Page number
- `limit`: Items per page

**Response:**
```json
{
  "success": true,
  "data": {
    "doctors": [
      {
        "_id": "60f7b3b3b3b3b3b3b3b3b3b5",
        "name": "Dr. John Smith",
        "specialty": "Cardiology",
        "qualifications": ["MD", "FACC"],
        "experience": 15,
        "rating": 4.9,
        "clinic": {
          "_id": "60f7b3b3b3b3b3b3b3b3b3b4",
          "name": "City Medical Center"
        },
        "availability": [
          {
            "day": "monday",
            "slots": [
              { "time": "09:00", "available": true },
              { "time": "10:00", "available": false }
            ]
          }
        ]
      }
    ]
  }
}
```

### Get Doctor by ID
```http
GET /doctors/60f7b3b3b3b3b3b3b3b3b3b5
```

### Create Doctor (Clinic Admin or Super Admin)
```http
POST /doctors
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Dr. Jane Doe",
  "specialty": "Dermatology",
  "qualifications": ["MD", "FAAD"],
  "experience": 10,
  "clinic": "60f7b3b3b3b3b3b3b3b3b3b4",
  "bio": "Experienced dermatologist",
  "consultationFee": 150
}
```

## Appointment Endpoints

### Get Appointments
```http
GET /appointments?user=60f7b3b3b3b3b3b3b3b3b3b3&clinic=60f7b3b3b3b3b3b3b3b3b3b4&status=confirmed
Authorization: Bearer <token>
```

**Query Parameters:**
- `user`: Filter by user ID
- `clinic`: Filter by clinic ID
- `doctor`: Filter by doctor ID
- `status`: Filter by appointment status
- `date`: Filter by date (YYYY-MM-DD)

### Create Appointment
```http
POST /appointments
Authorization: Bearer <token>
Content-Type: application/json

{
  "clinic": "60f7b3b3b3b3b3b3b3b3b3b4",
  "doctor": "60f7b3b3b3b3b3b3b3b3b3b5",
  "date": "2024-01-15",
  "time": "10:00",
  "service": "General Consultation",
  "notes": "Annual checkup",
  "patient": "60f7b3b3b3b3b3b3b3b3b3b3"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "appointment": {
      "_id": "60f7b3b3b3b3b3b3b3b3b3b6",
      "clinic": {
        "_id": "60f7b3b3b3b3b3b3b3b3b3b4",
        "name": "City Medical Center"
      },
      "doctor": {
        "_id": "60f7b3b3b3b3b3b3b3b3b3b5",
        "name": "Dr. John Smith"
      },
      "patient": {
        "_id": "60f7b3b3b3b3b3b3b3b3b3b3",
        "name": "John Doe"
      },
      "date": "2024-01-15",
      "time": "10:00",
      "status": "confirmed",
      "service": "General Consultation",
      "notes": "Annual checkup"
    }
  }
}
```

### Update Appointment
```http
PUT /appointments/60f7b3b3b3b3b3b3b3b3b3b6
Authorization: Bearer <token>
Content-Type: application/json

{
  "date": "2024-01-16",
  "time": "11:00",
  "notes": "Updated notes"
}
```

### Cancel Appointment
```http
DELETE /appointments/60f7b3b3b3b3b3b3b3b3b3b6
Authorization: Bearer <token>
```

## User Endpoints

### Get User Profile
```http
GET /users/profile
Authorization: Bearer <token>
```

### Update User Profile
```http
PUT /users/profile
Authorization: Bearer <token>
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1-555-0123",
  "address": {
    "street": "789 Pine St",
    "city": "Downtown",
    "state": "CA",
    "zipCode": "90210"
  }
}
```

### Get User Appointments
```http
GET /users/appointments
Authorization: Bearer <token>
```

## Admin Endpoints

### Get System Analytics (Super Admin Only)
```http
GET /admin/analytics
Authorization: Bearer <super-admin-token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "totalUsers": 1250,
    "totalClinics": 45,
    "totalDoctors": 180,
    "totalAppointments": 3200,
    "monthlyGrowth": {
      "users": 15,
      "appointments": 25,
      "revenue": 30
    },
    "topClinics": [
      {
        "name": "City Medical Center",
        "appointments": 450,
        "rating": 4.8
      }
    ]
  }
}
```

### Get Clinic Analytics (Clinic Admin)
```http
GET /admin/clinics/60f7b3b3b3b3b3b3b3b3b3b4/analytics
Authorization: Bearer <clinic-admin-token>
```

### Manage Users (Super Admin Only)
```http
GET /admin/users?role=clinic_admin&page=1&limit=10
Authorization: Bearer <super-admin-token>
```

### Create Clinic Admin (Super Admin Only)
```http
POST /admin/users
Authorization: Bearer <super-admin-token>
Content-Type: application/json

{
  "email": "clinic@example.com",
  "password": "password123",
  "firstName": "Clinic",
  "lastName": "Admin",
  "role": "clinic_admin",
  "clinic": "60f7b3b3b3b3b3b3b3b3b3b4"
}
```

## Error Responses

All endpoints return consistent error responses:

```json
{
  "success": false,
  "error": "Error message",
  "code": "ERROR_CODE"
}
```

**Common Error Codes:**
- `VALIDATION_ERROR`: Input validation failed
- `AUTHENTICATION_ERROR`: Invalid or missing token
- `AUTHORIZATION_ERROR`: Insufficient permissions
- `NOT_FOUND`: Resource not found
- `DUPLICATE_ERROR`: Resource already exists
- `SERVER_ERROR`: Internal server error

## Rate Limiting

API endpoints are rate-limited:
- 100 requests per 15 minutes per IP
- Authentication endpoints: 5 requests per minute per IP

## Pagination

List endpoints support pagination:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "pages": 10
  }
}
```

## Search and Filtering

Most list endpoints support:
- Text search across relevant fields
- Filtering by specific criteria
- Sorting by various fields
- Date range filtering

Example:
```http
GET /clinics?search=cardiology&location=downtown&rating=4&sort=rating&order=desc
``` 