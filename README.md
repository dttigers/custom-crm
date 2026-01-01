# Custom CRM

A self-hosted CRM application built with Node.js, Express, React, and MariaDB with contact management, email tracking, and multi-user support.

## Features

- **Contact Management**: Create, update, and manage contacts with detailed information
- **Company Management**: Track companies and associate contacts with them
- **Email Tracking**: Send and track emails with open notifications
- **Multi-User Support**: Multiple users with role-based access
- **Activity Timeline**: Track all interactions and changes
- **Dashboard**: Overview of contacts, companies, and recent activities
- **Authentication**: Secure JWT-based authentication

## Tech Stack

### Backend
- Node.js & Express
- Prisma ORM
- MariaDB
- JWT Authentication
- bcryptjs for password hashing

### Frontend
- React 18
- React Router v6
- Vite
- Tailwind CSS
- Axios

## Prerequisites

- Node.js 18+
- MariaDB 10.5+
- npm or yarn

## Installation

### 1. Clone or navigate to the project directory

```bash
cd custom-crm
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file based on `.env.example`:

```bash
cp .env.example .env
```

Edit `.env` with your database credentials:

```env
DATABASE_URL="mysql://username:password@localhost:3306/crm_db"
JWT_SECRET="your-secure-secret-key-change-this"
PORT=5000
NODE_ENV=development
```

### 3. Create the MariaDB database

```bash
mysql -u root -p
```

```sql
CREATE DATABASE crm_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
EXIT;
```

### 4. Run database migrations

```bash
npx prisma migrate dev --name init
```

This will create all necessary tables in your database.

### 5. Set up the frontend

```bash
cd ../frontend
npm install
```

Optionally create a `.env` file for frontend configuration:

```env
VITE_API_URL=http://localhost:5000/api
```

## Running the Application

### Development Mode

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

The backend will run on `http://localhost:5000`

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

The frontend will run on `http://localhost:3000`

### Production Build

**Backend:**
```bash
cd backend
npm start
```

**Frontend:**
```bash
cd frontend
npm run build
npm run preview
```

## Usage

### First Time Setup

1. Navigate to `http://localhost:3000/register`
2. Create your first admin account
3. Start adding contacts and companies

### User Roles

- **admin**: Full access to all features, can manage users
- **user**: Can manage contacts, companies, and emails

### Email Tracking

When you send an email through the CRM:
1. The email is logged with a tracking pixel
2. When the recipient opens the email, it's automatically marked as "Opened"
3. You can see open status in the contact detail page and emails list

### API Endpoints

#### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

#### Contacts
- `GET /api/contacts` - Get all contacts (with optional filters)
- `GET /api/contacts/:id` - Get contact details
- `POST /api/contacts` - Create contact
- `PUT /api/contacts/:id` - Update contact
- `DELETE /api/contacts/:id` - Delete contact

#### Companies
- `GET /api/companies` - Get all companies
- `GET /api/companies/:id` - Get company details
- `POST /api/companies` - Create company
- `PUT /api/companies/:id` - Update company
- `DELETE /api/companies/:id` - Delete company

#### Emails
- `GET /api/emails` - Get all emails
- `GET /api/emails/:id` - Get email details
- `POST /api/emails` - Create/send email
- `POST /api/emails/:id/track-open` - Track email open
- `GET /api/emails/track/:id/pixel.gif` - Tracking pixel endpoint

#### Users
- `GET /api/users` - Get all users
- `GET /api/users/me` - Get current user
- `PUT /api/users/:id/role` - Update user role (admin only)

#### Activities
- `GET /api/activities` - Get all activities
- `POST /api/activities` - Create activity

## Database Schema

### Users
- Authentication and user management
- Role-based permissions

### Contacts
- Personal and professional information
- Assignment to users
- Status tracking

### Companies
- Company information
- Website, industry, size

### Emails
- Email subject and body
- Direction (inbound/outbound)
- Open tracking with timestamps

### Activities
- Audit trail of all actions
- Timeline of interactions

## Security Features

- Password hashing with bcrypt
- JWT token authentication
- Protected API routes
- SQL injection prevention with Prisma
- XSS protection

## Deployment

### Self-Hosting on Your Server

1. **Set up MariaDB** on your server
2. **Clone the repository** to your server
3. **Install dependencies** for both backend and frontend
4. **Configure environment variables** with production settings
5. **Run migrations** to set up the database
6. **Build the frontend**: `cd frontend && npm run build`
7. **Serve the frontend** using nginx or another web server
8. **Run the backend** with a process manager like PM2:
   ```bash
   npm install -g pm2
   cd backend
   pm2 start server.js --name crm-backend
   ```

### Nginx Configuration Example

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        root /path/to/custom-crm/frontend/dist;
        try_files $uri /index.html;
    }

    location /api {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## Troubleshooting

### Database Connection Issues
- Verify MariaDB is running: `systemctl status mariadb`
- Check DATABASE_URL in `.env` file
- Ensure database user has proper permissions

### Port Conflicts
- Change PORT in backend `.env` if 5000 is in use
- Change port in frontend `vite.config.js` if 3000 is in use

### Prisma Issues
- Delete `node_modules` and `package-lock.json`, then reinstall
- Run `npx prisma generate` to regenerate Prisma client
- Check Prisma schema syntax

## License

MIT

## Support

For issues or questions, please create an issue in the project repository.
# custom-crm
# custom-crm
# custom-crm
