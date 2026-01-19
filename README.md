# HR Management System UI

A professional, production-ready HR Management System built with Next.js 15, React functional components, and Tailwind CSS. Designed for HR professionals to manage job postings, applicants, resume parsing, and onboarding workflows.

## 🎯 Features Implemented

### ✅ Phase 1 - Core Features (Now Live)

#### 1. **Global Layout & Navigation**
- Sticky navbar with active route highlighting
- Responsive footer with company info and links
- Professional typography and spacing
- Mobile-first responsive design

#### 2. **Homepage Dashboard** (`/`)
- Hero section with call-to-action
- Feature overview cards (Jobs, Applicants, Onboarding)
- Quick stats display
- Resume parsing highlights
- Direct navigation to all core features

#### 3. **Job Posting List** (`/jobs`)
- Display all job postings in a card-based layout
- **Search functionality** - Search by job title or description
- **Filter by status** - Open or Closed jobs
- **Sort options**:
  - Recently Posted (default)
  - Title (A-Z)
  - Most Applicants
- Loading states and empty states
- Quick navigation to "Create Job" form
- Applicant count per job
- Professional status badges

#### 4. **Job Posting Form** (`/jobs/create`)
- **Controlled form inputs**:
  - Job Title (required, min 3 characters)
  - Department dropdown (Engineering, Product, Design, Sales, Marketing, HR)
  - Job Description (required, min 20 characters)
  - Required Skills (tag-based input)
  - Education Requirement (required)
  - Experience Requirement (required)
  - Salary Range (optional)
- **Client-side validation** with real-time error messages
- **Skill management** - Add/remove skills with Enter key or button
- Form submission with loading state
- Success message with redirect to jobs list
- Cancel button to discard changes

#### 5. **Reusable Components**
- `Navbar.tsx` - Sticky navigation with active route detection
- `Footer.tsx` - Professional footer with links
- `JobCard.tsx` - Job display card with skills and applicant count
- `StatusBadge.tsx` - Status indicator for various states
- `ApplicantCard.tsx` - Applicant display with skills
- `ResumeCard.tsx` - Resume preview card
- `OnboardingTask.tsx` - Onboarding checklist task

#### 6. **Mock Data**
- 5 sample job postings with realistic data
- 5 applicants with skills and status
- 5 resume entries with education and experience
- 5 onboarding tasks with priorities

## 📁 Project Structure

```
internship/
├── app/
│   ├── layout.tsx              # Global layout with Navbar & Footer
│   ├── page.tsx                # Homepage dashboard
│   ├── globals.css             # Global Tailwind styles
│   ├── jobs/
│   │   ├── page.tsx            # Job Postings List
│   │   ├── create/
│   │   │   └── page.tsx        # Create Job Form
│   │   └── [id]/
│   │       └── page.tsx        # Job Detail (coming soon)
│   ├── applicants/
│   │   └── page.tsx            # Applicant Tracking (coming soon)
│   ├── resume-parsing/
│   │   └── page.tsx            # Resume Parsing (coming soon)
│   ├── onboarding/
│   │   └── page.tsx            # Onboarding Management (coming soon)
│   └── not-found.tsx           # 404 page (coming soon)
├── components/
│   ├── Navbar.tsx              # Navigation component
│   ├── Footer.tsx              # Footer component
│   ├── JobCard.tsx             # Job card component
│   ├── ApplicantCard.tsx       # Applicant card component
│   ├── ResumeCard.tsx          # Resume card component
│   ├── OnboardingTask.tsx      # Onboarding task component
│   └── StatusBadge.tsx         # Status badge component
├── lib/
│   └── mockData.ts             # Mock data for development
├── public/                     # Static assets
├── package.json
├── tsconfig.json               # TypeScript configuration
├── tailwind.config.ts          # Tailwind CSS configuration
├── next.config.ts              # Next.js configuration
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ (20+ recommended)
- npm 9+

### Installation

1. **Navigate to project directory**
```bash
cd c:\internship
```

2. **Install dependencies** (already done during setup)
```bash
npm install
```

3. **Start development server**
```bash
npm run dev
```

The application will be available at `http://localhost:3000`

### Build for Production

```bash
npm run build
npm run start
```

## 🎨 Design Features

### Tailwind CSS Implementation
- **Mobile-first** responsive design
- **Consistent spacing** using Tailwind scale
- **Professional color scheme**:
  - Primary: Blue (`bg-blue-600`)
  - Success: Green (`bg-green-50`)
  - Warning: Yellow (`bg-yellow-50`)
  - Error: Red (`bg-red-50`)
- **Typography hierarchy** with clear h1, h2, h3 tags
- **Shadow effects** for depth and visual hierarchy
- **Smooth transitions** and hover states

### Responsive Breakpoints
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## 📝 Form Validation

### Job Creation Form
- **Real-time validation** with instant error feedback
- **Character count** for description field
- **Required fields**: Title, Description, Department, Education, Experience, Skills
- **Optional fields**: Salary
- **Skill management**: Visual chips with remove functionality
- **Submit handling**: Loading state, success message, redirect

## 🔄 State Management

- **React Hooks**: `useState`, `useEffect`, `useMemo`
- **Client-side state**: Form data, filters, sorting
- **Controlled components**: All form inputs are controlled
- **Memoization**: Filtered/sorted lists for performance

## 📱 Responsive Design

All pages are fully responsive:

- **Navigation**: Mobile hamburger menu support (skeleton)
- **Cards**: Grid layout adjusts from 1 column (mobile) to multiple columns
- **Forms**: Single column on mobile, maintains readability
- **Tables/Lists**: Stack on mobile, horizontal layout on desktop

## 🎯 SEO Optimization

- **Metadata API**: Global metadata in layout
- **Page titles**: Descriptive titles for each page
- **Semantic HTML**: Proper heading hierarchy
- **Image optimization**: Using Next.js Image component

## 🧪 Testing the Application

### Homepage (`/`)
- View feature overview
- Navigate to all major features

### Job Postings (`/jobs`)
- Search jobs by title/description
- Filter by Open/Closed status
- Sort by date, title, or applicants
- Click "New Job" to create posting
- Click job card to view details

### Create Job (`/jobs/create`)
- Fill out all required fields
- Add multiple skills
- Test validation (submit empty form)
- Test character limits
- Submit successful job posting

## 📚 Available Routes

| Route | Component | Status |
|-------|-----------|--------|
| `/` | Homepage | ✅ Complete |
| `/jobs` | Job List | ✅ Complete |
| `/jobs/create` | Create Job | ✅ Complete |
| `/jobs/[id]` | Job Detail | 🚀 Coming Next |
| `/applicants` | Applicant Tracking | 🚀 Coming Next |
| `/resume-parsing` | Resume Parser | 🚀 Coming Next |
| `/onboarding` | Onboarding Mgmt | 🚀 Coming Next |

## 🔧 Tech Stack

- **Framework**: Next.js 16.1.3 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Runtime**: Node.js
- **Package Manager**: npm
- **Linting**: ESLint

## 📦 Dependencies

```json
{
  "dependencies": {
    "next": "16.1.3",
    "react": "^19.0.0-rc",
    "react-dom": "^19.0.0-rc"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "eslint": "^9",
    "eslint-config-next": "16.1.3",
    "tailwindcss": "^4",
    "typescript": "^5"
  }
}
```

## 🎓 Code Quality

- ✅ ESLint compliant
- ✅ TypeScript strict mode
- ✅ Functional components only
- ✅ No prop drilling (state lifted when needed)
- ✅ Clean, readable code with meaningful names
- ✅ No unused variables or imports
- ✅ Comments only where necessary

## 🚀 Performance Optimizations

- **Code splitting**: Next.js automatic route-based splitting
- **Image optimization**: Using Next.js Image component
- **Memoization**: `useMemo` for filtered/sorted lists
- **Client-side rendering**: Jobs page uses CSR for interactivity
- **Production build**: Turbopack compilation for fast builds

## 🔒 Security Features

- **No sensitive data**: Using only mock data
- **XSS Protection**: React's built-in escaping
- **CSRF Protection**: Built into Next.js

## 📋 Future Enhancements

### Phase 2
- [ ] Job Detail Page (`/jobs/[id]`)
- [ ] Applicant Tracking Page (`/applicants`)
- [ ] Resume Parsing Page (`/resume-parsing`)
- [ ] Onboarding Management Page (`/onboarding`)

### Phase 3
- [ ] Backend API integration
- [ ] Database implementation
- [ ] Authentication & Authorization
- [ ] File upload for resumes
- [ ] Email notifications
- [ ] Advanced filtering and search

### Phase 4
- [ ] Dark mode support
- [ ] Analytics dashboard
- [ ] Export functionality (CSV, PDF)
- [ ] Bulk operations
- [ ] Advanced reporting

## 🤝 Contributing

Guidelines for extending the project:

1. **Add new pages**: Create in `app/` directory using App Router
2. **Create components**: Place in `components/` with TypeScript
3. **Update styles**: Use Tailwind CSS classes
4. **Add mock data**: Extend `lib/mockData.ts`
5. **Maintain consistency**: Follow existing patterns and naming conventions

## 📄 License

This project is provided as-is for development purposes.

## 👨‍💻 Author

Senior UI/UX Engineer & Frontend Architect

---

**Happy Coding! 🎉**

For any questions or issues, refer to the Next.js documentation or check the component implementations in the `components/` directory.

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
