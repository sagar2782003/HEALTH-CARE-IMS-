# Healthcare Booking Platform - Setup Guide (Python/PostgreSQL)

## Prerequisites

- Python 3.11 or higher
- PostgreSQL 15 or higher
- Redis 7.0 or higher
- Node.js 16 or higher (for frontend)
- Docker and Docker Compose (optional, for containerized setup)

## Quick Start with Docker

1. **Clone and navigate to the project:**
   ```bash
   cd PROJECT 2.0
   ```

2. **Copy environment file:**
   ```bash
   cp env.example .env
   ```

3. **Start all services with Docker Compose:**
   ```bash
   docker-compose up -d
   ```

4. **Access the applications:**
   - Main Website: http://localhost:3000
   - Clinic Templates: http://localhost:3001
   - Admin Panel: http://localhost:3002
   - API Server: http://localhost:8000
   - API Docs: http://localhost:8000/api/docs

## Manual Setup

### 1. Install Dependencies

```bash
# Install Python dependencies
cd backend
pip install -r ../requirements.txt

# Install frontend dependencies
cd ../main-website && npm install
cd ../clinic-templates && npm install
cd ../admin-panels && npm install
cd ..
```

### 2. Database Setup

1. **Install PostgreSQL:**
   - Download from https://www.postgresql.org/download/
   - Or use Docker: `docker run -d -p 5432:5432 --name postgres -e POSTGRES_PASSWORD=password postgres:15`

2. **Install Redis:**
   - Download from https://redis.io/download
   - Or use Docker: `docker run -d -p 6379:6379 --name redis redis:7-alpine`

3. **Create database:**
   ```sql
   CREATE DATABASE healthcare_booking;
   CREATE USER healthcare_user WITH PASSWORD 'healthcare_password';
   GRANT ALL PRIVILEGES ON DATABASE healthcare_booking TO healthcare_user;
   ```

### 3. Environment Configuration

1. **Copy environment file:**
   ```bash
   cp env.example .env
   ```

2. **Edit .env file with your configuration:**
   ```bash
   # Update these values according to your setup
   DATABASE_URL=postgresql://healthcare_user:healthcare_password@localhost:5432/healthcare_booking
   SECRET_KEY=your-super-secret-key
   SMTP_USER=your-email@gmail.com
   SMTP_PASSWORD=your-app-password
   ```

### 4. Database Migrations

```bash
# Initialize Alembic (first time only)
cd backend
alembic init migrations

# Create initial migration
alembic revision --autogenerate -m "Initial migration"

# Apply migrations
alembic upgrade head
```

### 5. Start Development Servers

```bash
# Terminal 1: Start backend server
cd backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Terminal 2: Start main website
cd main-website && npm start

# Terminal 3: Start clinic template (optional)
cd ../clinic-templates && npm start

# Terminal 4: Start admin panel (optional)
cd ../admin-panels && npm start
```

## Database Initialization

### Create Super Admin

The super admin is automatically created when the application starts. Default credentials:
- Email: `admin@healthcare.com`
- Password: `admin123`

### Create Sample Clinics

1. **Login as super admin:**
   ```bash
   curl -X POST http://localhost:8000/api/v1/auth/login \
     -H "Content-Type: application/json" \
     -d '{
       "email": "admin@healthcare.com",
       "password": "admin123"
     }'
   ```

2. **Create clinic (requires authentication):**
   ```bash
   curl -X POST http://localhost:8000/api/v1/clinics \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_JWT_TOKEN" \
     -d '{
       "name": "City Medical Center",
       "description": "Leading healthcare provider in downtown",
       "address": {
         "street": "123 Main St",
         "city": "Downtown",
         "state": "CA",
         "zip_code": "90210"
       },
       "contact": {
         "phone": "+1-555-0123",
         "email": "info@citymedical.com"
       },
       "specialties": ["Cardiology", "Orthopedics", "General Medicine"]
     }'
   ```

## API Documentation

### Authentication Endpoints

- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/login` - User login
- `GET /api/v1/auth/me` - Get current user
- `POST /api/v1/auth/refresh` - Refresh token

### Clinic Endpoints

- `GET /api/v1/clinics` - List all clinics
- `GET /api/v1/clinics/{id}` - Get clinic details
- `POST /api/v1/clinics` - Create new clinic
- `PUT /api/v1/clinics/{id}` - Update clinic
- `DELETE /api/v1/clinics/{id}` - Delete clinic

### Doctor Endpoints

- `GET /api/v1/doctors` - List doctors
- `GET /api/v1/doctors/{id}` - Get doctor details
- `POST /api/v1/doctors` - Create doctor
- `PUT /api/v1/doctors/{id}` - Update doctor

### Appointment Endpoints

- `GET /api/v1/appointments` - List appointments
- `POST /api/v1/appointments` - Create appointment
- `PUT /api/v1/appointments/{id}` - Update appointment
- `DELETE /api/v1/appointments/{id}` - Cancel appointment

## Clinic ID System

Each clinic receives a unique 6-character alphanumeric ID (e.g., `CLN001`, `HSP042`).

### Accessing Clinic Websites

- **Direct access:** `http://localhost:3001/clinic/CLN001`
- **Main website redirect:** `http://localhost:3000/clinic/CLN001`
- **Search by ID:** Enter clinic ID in search bar

### Clinic Admin Access

- **Admin panel:** `http://localhost:3002/clinic/CLN001/admin`
- **Login required:** Use clinic admin credentials

## Super Admin Features

### Access Control

- **Super admin panel:** `http://localhost:3002/super-admin`
- **All data access:** Can view and modify all clinics
- **User management:** Can manage all users
- **System settings:** Can configure platform settings

### Clinic Management

- Create new clinics
- Assign clinic admins
- Monitor clinic performance
- Access all clinic data

## Development Workflow

### Adding New Features

1. **Backend changes:**
   - Add models in `backend/app/models/`
   - Add endpoints in `backend/app/api/v1/endpoints/`
   - Add services in `backend/app/services/`

2. **Frontend changes:**
   - Main website: `main-website/src/`
   - Clinic templates: `clinic-templates/src/`
   - Admin panels: `admin-panels/src/`

3. **Database changes:**
   - Update models in `backend/app/models/`
   - Create migrations: `alembic revision --autogenerate -m "Description"`
   - Apply migrations: `alembic upgrade head`

### Testing

```bash
# Run backend tests
cd backend && pytest

# Run frontend tests
cd main-website && npm test
```

## Deployment

### Production Setup

1. **Environment variables:**
   - Set `DEBUG=false`
   - Use strong SECRET_KEY
   - Configure production database
   - Set up SSL certificates

2. **Build applications:**
   ```bash
   cd main-website && npm run build
   cd ../clinic-templates && npm run build
   cd ../admin-panels && npm run build
   ```

3. **Deploy with Docker:**
   ```bash
   docker-compose -f docker-compose.prod.yml up -d
   ```

## Troubleshooting

### Common Issues

1. **PostgreSQL connection failed:**
   - Check if PostgreSQL is running
   - Verify connection string in .env
   - Check network connectivity

2. **JWT token issues:**
   - Verify SECRET_KEY is set
   - Check token expiration
   - Ensure proper authorization headers

3. **CORS errors:**
   - Update CORS_ORIGINS in .env
   - Check frontend API URL configuration

4. **Port conflicts:**
   - Change ports in .env file
   - Kill processes using required ports

### Logs

```bash
# View backend logs
docker logs healthcare-backend

# View frontend logs
docker logs healthcare-main-website

# View database logs
docker logs healthcare-postgres
```

## Support

For issues and questions:
- Check the README.md file
- Review API documentation at http://localhost:8000/api/docs
- Check server logs for errors
- Verify environment configuration 