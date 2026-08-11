# E-Governance Application - Next.js Frontend

A comprehensive multi-role e-governance application built with **Next.js 13** and **Tailwind CSS** that provides seamless access to government services for citizens, doctors, employees, and administrators.

**Live Demo:** [https://e-governance-project-with-next-js.vercel.app](https://e-governance-project-with-next-js.vercel.app)

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Configuration](#configuration)
- [Key Pages & Components](#key-pages--components)
- [API Integration](#api-integration)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### Multi-Role Access
- **Doctor Portal**: Login, appointment management, patient records, blog posts
- **Citizen Portal**: Access government services and information
- **Employee Portal**: Administrative tasks and document management
- **Admin Portal**: System administration and oversight

### Doctor Dashboard Features
- ✅ Secure user authentication with email/password
- ✅ Appointment booking system with file uploads
- ✅ Blog management and viewing capabilities
- ✅ Patient information management
- ✅ Session-based access control

### General Features
- 🎨 Responsive UI with Tailwind CSS
- 📱 Mobile-friendly design
- 🔐 Form validation with react-hook-form
- 📊 Data visualization with Recharts
- 🚀 Server-side rendering (SSR) for dynamic pages
- 🔌 RESTful API integration with Axios

## 🛠 Tech Stack

- **Frontend Framework**: Next.js 13.2
- **React Version**: 18.2
- **Styling**: Tailwind CSS 3.3 + PostCSS
- **Form Handling**: react-hook-form 7.43
- **HTTP Client**: Axios 1.3
- **Data Visualization**: Recharts 2.6
- **Linting**: ESLint

## 📁 Project Structure

```
├── pages/                           # Next.js pages and routing
│   ├── index.js                    # Home page - Role selector
│   ├── _app.js                     # App component wrapper
│   ├── 404.js                      # Custom 404 error page
│   ├── api/
│   │   └── hello.js               # Sample API route
│   └── doctor/                     # Doctor portal
│       ├── signIn.js              # Doctor login page
│       ├── dashboard.js           # Doctor dashboard
│       ├── makeAppointment.js     # Appointment booking form
│       ├── forgotPassword.js      # Password reset page
│       ├── blogs/
│       │   └── [id].js            # Dynamic blog post view
│       └── component/
│           ├── layout.js          # Master layout wrapper
│           ├── header.js          # Page header component
│           ├── footer.js          # Footer component
│           ├── bloglayout.js      # Blog display layout
│           └── sessioncheck.js    # Session validation
├── styles/
│   └── globals.css                # Global styles
├── public/                         # Static assets
├── next.config.js                 # Next.js configuration
├── tailwind.config.js             # Tailwind CSS configuration
├── package.json                   # Project dependencies
└── postcss.config.js              # PostCSS configuration
```

## 🚀 Getting Started

### Prerequisites
- Node.js 16 or higher
- npm or yarn package manager

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/raselahmed1337/EGovernanceProject_with_NextJS.git
   cd EGovernanceProject_with_NextJS
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Open your browser:**
   Navigate to [http://localhost:9000](http://localhost:9000) to see the application.

## 📝 Available Scripts

In the project directory, you can run:

- **`npm run dev`** - Start the development server (runs on port 9000)
- **`npm run build`** - Build the application for production
- **`npm run start`** - Start the production server (runs on port 9000)
- **`npm run lint`** - Run ESLint to check code quality

## ⚙️ Configuration

### Next.js Configuration (`next.config.js`)
- Remote image patterns configured for backend API
- Image format optimization (AVIF, WebP)
- React strict mode enabled

### Tailwind Configuration (`tailwind.config.js`)
- Content paths include all `.js`, `.jsx`, and `.html` files in pages directory
- Custom input background color
- Standard Tailwind utilities enabled

### Environment Variables
The application connects to the backend API at:
```
https://egovernanceprojectwithnestjs-production.up.railway.app
```

*Note: Update API endpoints in your environment if needed.*

## 🔑 Key Pages & Components

### Home Page (`pages/index.js`)
- Role selection dropdown (Admin, Employee, Doctor, Citizen)
- Navigation to role-specific sections
- Built with Tailwind CSS for responsive design

### Doctor Sign In (`pages/doctor/signIn.js`)
- Email and password validation
- Form error handling
- Session storage for authenticated users
- Redirect to dashboard on successful login

### Appointment Booking (`pages/doctor/makeAppointment.js`)
- Multi-field form with comprehensive patient information
- Image file upload validation
- Real-time form submission
- Success/error message handling

### Blog Management (`pages/doctor/blogs/[id].js`)
- Dynamic routing with blog ID parameter
- Server-side rendering for SEO
- Session validation before access

### Layout Components
- **Header**: Page title and favicon management
- **Footer**: Consistent footer with copyright info
- **Layout**: Master wrapper for all doctor pages

## 🔗 API Integration

All API calls are made using **Axios** to the backend NestJS server:

- **Authentication**: `POST /doctor/signin/`
- **Appointments**: `POST /doctor/makeAppointment/`
- **Blog Details**: `GET /doctor/finddoctorbyblog/:id`

Credentials are stored in browser `sessionStorage` for session management.

## 📦 Dependencies

### Main Dependencies
- `next@13.2.4` - React framework
- `react@18.2.0` - UI library
- `react-dom@18.2.0` - React DOM rendering
- `tailwindcss@3.3.1` - Utility-first CSS framework
- `react-hook-form@7.43.9` - Efficient form handling
- `axios@1.3.4` - HTTP client
- `recharts@2.6.2` - Composable chart library

### Dev Dependencies
- `autoprefixer@10.4.14` - PostCSS plugin
- `postcss@8.4.22` - CSS transformation tool
- `eslint@8.37.0` - Code quality tool

## 🚢 Deployment

The application is deployed on **Vercel**. To deploy:

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Vercel will automatically build and deploy on push

[View Live Demo](https://e-governance-project-with-next-js.vercel.app)

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For issues, questions, or feature requests, please open an issue on the [GitHub repository](https://github.com/raselahmed1337/EGovernanceProject_with_NextJS).

---

**Author**: Rasel Ahmed

**Repository**: [raselahmed1337/EGovernanceProject_with_NextJS](https://github.com/raselahmed1337/EGovernanceProject_with_NextJS)
