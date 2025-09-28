# Blog Platform

## Project Overview
This is a full-stack blog application built with **Next.js** (frontend) and **Node.js/Express** (backend). It allows multiple users to register, login, post blogs, comment on other blogs, and manage their profiles via a dashboard.  

**Key Features:**  
- User registration and authentication (JWT-based).  
- Dashboard for managing blogs, comments, and profile.  
- Dynamic blog listing and individual blog pages.  
- Multi-user support: each user can post and comment.  
- Responsive UI built with Tailwind CSS.  
- Optional email notifications via EmailJS.  
- Blog image uploads using Multer.  

---

## Tech Stack
| Layer | Technology |
|-------|------------|
| Frontend | Next.js, React, Tailwind CSS |
| Backend | Node.js, Express |
| Database | MongoDB (via Mongoose) |
| Authentication | JWT, Bcrypt |
| APIs | REST APIs |
| File Upload | Multer |
| Email | EmailJS |

---

## Installation

### Clone the repository
```bash
git clone <your-repo-link>
cd <repo-folder>

---
## **Setup Instructions**

### **Frontend**

cd client
npm install
npm run dev

## Backend
cd server
npm install
npm run dev

## **.env**
MONGO_URI=<your_mongodb_connection_string>
JWT_SECRET=<your_jwt_secret>
EMAILJS_SERVICE_ID=<your_emailjs_service_id>
EMAILJS_TEMPLATE_ID=<your_emailjs_template_id>
EMAILJS_PUBLIC_KEY=<your_emailjs_public_key>


