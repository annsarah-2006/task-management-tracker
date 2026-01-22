# Task Management Tracker

A modern, production-ready Angular v17+ web application for efficient task and project management. Built with TypeScript, Angular Material, and RxJS for reactive data flow.

## 🚀 Features

### Task Management
- **Create, Read, Update, Delete (CRUD)** tasks with real-time updates
- **Task Categories** - Organize tasks by custom categories
- **Priority Levels** - High, Medium, Low priority assignments
- **Due Dates** - Set and track task deadlines
- **Completion Status** - Mark tasks as complete/incomplete
- **Metadata** - View creation date and modification history

### User Interface
- **Dual View Modes**
  - Card Grid View - Visual task cards with priority color coding
  - Table List View - Detailed task listings with sorting
- **Theme Support** - Light and Dark theme toggle with persistent preferences
- **Material Design** - Azure/Blue Material Design theme for professional appearance
- **Responsive Layout** - Works seamlessly on desktop, tablet, and mobile devices

### Filtering & Sorting
- **Filter by Category** - Show tasks from specific categories
- **Filter by Priority** - Focus on high, medium, or low priority tasks
- **Filter by Status** - View all, completed, or pending tasks
- **Sort by Priority** - Arrange tasks by importance level
- **Sort by Due Date** - Order tasks by deadline proximity
- **Progress Tracking** - Visual progress bar showing completion percentage

### Data Persistence
- **Local Storage** - Tasks automatically saved to browser storage
- **Automatic Sync** - Real-time updates across all components
- **Data Recovery** - Loaded automatically on application restart

### Advanced Features
- **Custom Pipes** - Reusable filtering and sorting logic
- **Custom Directives** - Visual enhancements for task highlighting
- **Reactive Forms** - Comprehensive form validation with error messages
- **Confirmation Dialogs** - Safety confirmations for destructive operations
- **Route Guards** - Authentication-based access control

## 📋 Project Structure

```
src/
├── app/
│   ├── models/
│   │   └── task.model.ts           # Data models and interfaces
│   ├── services/
│   │   ├── task.service.ts         # Task CRUD and localStorage
│   │   └── auth.service.ts         # Mock authentication
│   ├── guards/
│   │   └── auth.guard.ts           # Route protection
│   ├── pipes/
│   │   └── task-filters.pipe.ts    # 5 custom filtering/sorting pipes
│   ├── directives/
│   │   └── highlight.directive.ts  # Task styling directives
│   ├── components/
│   │   ├── navbar/                 # Navigation and theme toggle
│   │   ├── task-list/              # Main task display
│   │   ├── task-form/              # Create new tasks
│   │   ├── task-detail/            # View/edit individual tasks
│   │   ├── completed-tasks/        # Completed tasks view
│   │   └── confirm-dialog/         # Reusable confirmation dialog
│   ├── app.routes.ts               # Route configuration
│   ├── app.config.ts               # Application providers
│   ├── app.ts                      # Root component
│   └── app.html                    # Root template
├── styles.scss                     # Global styles and Material theme
└── main.ts                         # Bootstrap entry point
```

## 🛠️ Technology Stack

- **Angular**: v17+ with standalone components
- **TypeScript**: Strong typing and modern JavaScript
- **Angular Material**: Professional UI component library
- **RxJS**: Reactive programming with Observables
- **SCSS**: Advanced styling with variables and mixins
- **Angular CLI**: Build tooling and development server
- **esbuild**: Fast JavaScript bundler

## 📦 Installation

### Prerequisites
- Node.js 18+ and npm 9+
- Angular CLI v17+

### Setup Steps

1. **Navigate to project directory**
```bash
cd task-management-tracker
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development server**
```bash
npm start
```
Application available at http://localhost:4200

4. **Build for production**
```bash
npm run build
```
Output: `dist/task-management-tracker/`

## 🎯 Usage Guide

### Creating a Task
1. Click **"Add New Task"** in the navbar or navigate to `/add-task`
2. Fill in task details:
   - **Title** (required, 3-100 characters)
   - **Description** (required, 10-500 characters)
   - **Category** (select or create new)
   - **Priority** (High, Medium, Low)
   - **Due Date** (optional)
3. Click **"Create Task"**

### Viewing Tasks
- **All Tasks**: Navigate to `/tasks` to see all tasks
- **Completed Tasks**: View completed tasks at `/completed`
- **Task Details**: Click a task card/row to view full details at `/task/:id`

### Managing Tasks
- **Edit Task**: Click edit button in task detail view
- **Mark Complete**: Click checkbox to toggle completion status
- **Delete Task**: Click delete button (confirmation required)
- **Clear All Completed**: In completed tasks view (confirmation required)

### Filtering & Sorting
1. In task list view, use the **Filter** dropdown:
   - By Category: Select specific categories
   - By Priority: Show High, Medium, or Low priority
   - By Status: All, Completed, or Pending
2. Use **Sort** dropdown to arrange by Priority or Due Date

### Theme Toggle
- Click the **theme toggle button** (sun/moon icon) in navbar
- Light/Dark theme preference saved automatically

## 📝 Data Models

### Task
```typescript
interface Task {
  id: string;                    // Unique identifier (UUID)
  title: string;                 // Task title
  description: string;           // Task description
  category: Category;            // Associated category
  priority: 'High' | 'Medium' | 'Low';
  dueDate?: Date;               // Optional deadline
  completed: boolean;           // Completion status
  createdAt: Date;              // Creation timestamp
}
```

### Category
```typescript
interface Category {
  id: string;                    // Unique identifier
  name: string;                  // Category name
}
```

### User
```typescript
interface User {
  id: string;                    // Unique identifier
  name: string;                  // User name
  email: string;                 // User email
}
```

## 🔧 Available Routes

| Route | Component | Purpose |
|-------|-----------|---------|
| `/` | - | Redirects to `/tasks` |
| `/tasks` | TaskListComponent | Main task list view |
| `/add-task` | TaskFormComponent | Create new task form |
| `/task/:id` | TaskDetailComponent | View/edit individual task |
| `/completed` | CompletedTasksComponent | View completed tasks |
| `**` | - | Catch-all redirect to `/tasks` |

## 🎨 Customization

### Theme Colors
Edit `src/styles.scss` to customize the Material theme:
```scss
$primary-color: #1976d2;        // Primary accent color
$accent-color: #ff4081;         // Accent color
$warn-color: #f44336;           // Warning color
```

### Task Categories
Categories are dynamic and created on-the-fly as tasks are created or edited.

### Validation Rules
Modify validation rules in component files:
- `task-form.component.ts` - Create form validation
- `task-detail.component.ts` - Edit form validation

## 🚀 Development Commands

```bash
# Development server with live reload
npm start

# Production build
npm run build

# Development build
npm run build:dev

# Run unit tests
npm test

# Run tests with coverage
npm run test:coverage

# Generate new component
ng generate component path/to/component

# Generate new service
ng generate service path/to/service
```

## 📊 Bundle Statistics

Production bundle includes:
- Main JavaScript: ~1.02 MB (205.85 kB gzipped)
- Styles CSS: ~8.57 kB (1.46 kB gzipped)
- **Total**: ~1.03 MB (207.31 kB gzipped)

## 🚀 Deployment

Built files are in `dist/task-management-tracker/`:
1. Deploy to any static hosting (Netlify, Vercel, GitHub Pages, AWS S3, etc.)
2. Configure server to serve `index.html` for all routes (SPA routing)
3. Set cache headers for production performance

### Deployment Platforms

**Netlify:**
```bash
npm run build
# Drag dist/task-management-tracker to Netlify
```

**Vercel:**
```bash
npm install -g vercel
vercel --prod
```

**GitHub Pages:**
```bash
npm run build
# Deploy dist/task-management-tracker contents
```

## 🧪 Testing

```bash
# Run unit tests
npm test

# Run tests with coverage
npm run test:coverage
```

## 📚 Components Documentation

### TaskListComponent
- Displays tasks in card or table view
- Supports filtering and sorting
- Shows progress bar and statistics
- **Location**: `src/app/components/task-list/`

### TaskFormComponent
- Reactive form for task creation
- Real-time validation feedback
- Category selection/creation
- **Location**: `src/app/components/task-form/`

### TaskDetailComponent
- View and edit individual tasks
- Edit mode toggle
- Metadata display (created date, due date)
- **Location**: `src/app/components/task-detail/`

### CompletedTasksComponent
- Displays completed tasks
- "Clear All" with confirmation
- Priority color coding
- **Location**: `src/app/components/completed-tasks/`

### NavbarComponent
- Navigation and branding
- Theme toggle
- User profile menu
- **Location**: `src/app/components/navbar/`

### ConfirmDialogComponent
- Reusable confirmation dialog
- Material Dialog integration
- Used for destructive operations
- **Location**: `src/app/components/confirm-dialog/`

## 🔌 Services

### TaskService
- CRUD operations for tasks
- localStorage persistence
- BehaviorSubject for reactive updates
- Category management
- **Location**: `src/app/services/task.service.ts`

### AuthService
- Mock authentication
- Login/logout functionality
- User session management
- **Location**: `src/app/services/auth.service.ts`

## 🎯 Custom Pipes

1. **FilterByCategoryPipe** - Filter tasks by category
2. **FilterByPriorityPipe** - Filter tasks by priority level
3. **FilterByCompletionPipe** - Filter by completion status
4. **SortByPriorityPipe** - Sort tasks by priority
5. **SortByDueDatePipe** - Sort tasks by due date

**Location**: `src/app/pipes/task-filters.pipe.ts`

## 🎨 Custom Directives

1. **HighlightTaskDirective** - Highlights overdue or high-priority tasks
2. **PriorityBadgeDirective** - Colors task elements based on priority

**Location**: `src/app/directives/highlight.directive.ts`

## 🔒 Security Considerations

- **Form Validation**: All inputs validated before storage
- **Route Guards**: AuthGuard protects sensitive routes
- **localStorage**: Data stored locally, no external API calls
- **XSS Prevention**: Angular's built-in sanitization

## ⚡ Performance Optimization

- **Initial Load**: ~207 kB gzipped
- **Code Splitting**: Single bundle with tree-shaking
- **Change Detection**: OnPush strategy recommended for components
- **Memory**: Efficient RxJS subscription management with auto-unsubscribe

## 🐛 Troubleshooting

### Tasks Not Persisting
- Check browser localStorage is enabled
- Clear browser cache and reload
- Check console for errors

### Theme Not Toggling
- Ensure localStorage is enabled
- Check Material theme CSS is loaded
- Verify navbar component imports

### Form Validation Not Working
- Ensure Validators are imported correctly
- Check form control names match template
- Verify FormBuilder injection in component

### Build Errors
- Delete `node_modules` and run `npm install`
- Clear Angular cache: `npm run build -- --no-cache`
- Update Angular CLI: `npm install -g @angular/cli@latest`

## 📄 License

This project is provided as-is for educational and commercial use.

## 👨‍💻 Author

Created with ❤️ using Angular v17+

## 🤝 Contributing

To extend this application:
1. Follow the existing component/service structure
2. Use reactive programming with RxJS
3. Maintain Material Design consistency
4. Add unit tests for new features
5. Follow Angular style guide

## 📞 Support

For issues or questions:
1. Check the troubleshooting section
2. Review component documentation
3. Check browser console for errors
4. Verify all dependencies are installed: `npm list`

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Angular Version**: 17+  
**Node Version**: 18+  
**License**: MIT

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
