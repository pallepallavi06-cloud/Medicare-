Project Folder Structure

hospital-management-system/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── context/
│   │   └── utils/
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── models/
│   │   ├── middlewares/
│   │   ├── utils/
│   │   └── config/
│   ├── swagger/
│   └── package.json
│
├── database/
│   └── schema.sql
│
├── .env.example
├── README.md
└── LICENSE

API Documentation

Swagger UI available at:

http://localhost:5000/api-docs

Environment Variables (.env)

PORT=5000
DATABASE_URL=postgresql://user:password@localhost:5432/hms
JWT_SECRET=your_jwt_secret
JWT_REFRESH_SECRET=your_refresh_secret


Bonus Features

Telemedicine (video consultation placeholder)

Email/SMS notifications (mock)

Medical device integration (mock data)

Export reports (PDF / CSV)


Deliverables

Complete frontend & backend source code

PostgreSQL database schema

Swagger API documentation

Setup instructions


Goal

To build a production-ready Hospital Management System that is:

Secure

Scalable

Maintainable

Easy to extend 

License

This project is licensed under the MIT License.
