# Klear Karma Admin Dashboard - Complete Scaffolding Prompt

## Project Overview

Create a sophisticated, production-ready admin dashboard for Klear Karma featuring:

- **Prominent "Demo Admin Login" button** with one-click authentication
- **iOS 26 liquid glassmorphism** aesthetics with advanced visual effects
- **Chakra-based design system** integration with energy flow animations
- **Real-time dashboard preview** cards showing live data
- **Complete admin portal** with all management pages
- **Responsive design** optimized for all devices
- **Accessibility-first** approach with WCAG 2.1 AA compliance

## Folder Structure Clarification

**Note**: This project uses a nested structure where:

- `/klear-karma-backend/` contains the main backend implementation
- Root `/src/` contains configuration and API documentation
- This is intentional for workspace organization and deployment separation

## Design Foundation

### Core Design Requirements

- **Style**: iOS 26 liquid glassmorphism with chakra-based color system
- **Layout**: Centered login card with floating demo button
- **Responsive**: Mobile-first approach (320px to 1280px)
- **Typography**: Inter for body text, Poppins for headings

### Color Palette (Chakra-Based)

- **Root Chakra**: Deep Red/Coral (0 65% 55%)
- **Sacral Chakra**: Warm Orange (15 70% 60%)
- **Solar Chakra**: Golden Yellow (45 75% 65%)
- **Heart Chakra**: Balanced Green (150 45% 55%)
- **Throat Chakra**: Clear Blue (200 60% 65%)
- **Third Eye Chakra**: Deep Indigo (260 70% 60%)
- **Crown Chakra**: Mystical Purple (280 75% 65%)

### Background System

- **Primary Background**: Deep space (#0a0a0a)
- **Secondary Background**: Card backgrounds (#1a1a1a)
- **Glass Effect**: Glassmorphism (rgba(255, 255, 255, 0.05))

### Glassmorphism Effects

- **Login Card**: Multi-layer gradient with backdrop blur, rounded corners, and complex shadows
- **Demo Button**: Chakra gradient with glow effects and hover animations
- **Floating Orbs**: Animated chakra energy orbs with rotation and floating motion
- **Liquid Background**: Animated radial gradients with flowing motion with strucutred noise 

## Component Architecture

### Core TypeScript Interfaces

- **AdminLoginFormProps**: Login form component props with demo login support
- **LoginCredentials**: Email, password, and remember me functionality
- **DemoAdminCredentials**: Readonly demo credentials with admin permissions
- **AdminAuthResponse**: Authentication response with admin data and JWT tokens
- **DashboardPreviewData**: Real-time dashboard metrics and activity data

### Advanced Demo Login Functionality

- **Demo Credentials**: Pre-configured admin credentials with full permissions
- **Environment Detection**: Support for production, staging, and development environments
- **Authentication Hook**: Custom React hook for managing login state and environment switching
- **Secure Token Storage**: JWT token management with localStorage integration
- **Error Handling**: Comprehensive error handling with user-friendly messages
- **Dashboard Preview**: Real-time data fetching for dashboard metrics
- **Animation System**: Button state animations with chakra energy effects

### Complete Admin Login Component

- **Liquid Glass Card**: Main login container with glassmorphism effects
- **Environment Selector**: Dropdown for production/staging/development switching
- **Demo Login Button**: One-click authentication with loading animations
- **Manual Login Form**: Email/password inputs with password visibility toggle
- **Dashboard Preview Cards**: Real-time metrics display after authentication
- **Floating Chakra Orbs**: Animated energy elements in background
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Accessibility**: ARIA labels, keyboard navigation, and screen reader support

## Step 3: Animation System & Chakra Energy Effects

### Framer Motion Configurations

- **Chakra Energy Variants**: Floating orb animations with opacity, scale, and rotation
- **Login Card Variants**: Entrance animations with staggered children
- **Demo Button Variants**: Hover, tap, and loading state animations
- **Dashboard Preview**: Slide-in animations for metric cards
- **Success/Error States**: Bounce and shake animations for feedback

### Custom CSS Animations

- **Chakra Pulse**: Rotating and scaling animations for energy orbs with opacity transitions
- **Liquid Glass Shimmer**: Moving highlight effect across glass surfaces with gradient positioning
- **Success Ripple**: Expanding circle animation for successful actions with scale and opacity
- **Floating Elements**: Vertical movement animations for background chakra orbs
- **Button States**: Hover, active, and loading state transitions with transform effects
- **Card Entrance**: Blur-to-focus animations with staggered timing for dashboard elements
- **Background Flow**: Animated gradient movements for liquid glassmorphism effects

## Step 4: Data Integration & Dashboard Preview

### Real-time Dashboard Data Fetching

- **Concurrent API Calls**: Fetch dashboard, users, and practitioners data simultaneously
- **Auto-refresh**: 30-second interval updates for real-time metrics
- **Error Handling**: Comprehensive error states with user-friendly messages
- **Token Management**: Secure JWT token handling with environment detection
- **Loading States**: Proper loading indicators during data fetching
- **Data Transformation**: Convert API responses to dashboard preview format

### Dashboard Preview Cards Component

- **Animated Cards**: Staggered entrance animations for metric display
- **Chakra-themed Icons**: Users, practitioners, and appointments with energy indicators
- **Real-time Values**: Live updating numbers with locale formatting
- **Glassmorphism Design**: Transparent cards with backdrop blur effects
- **Color Coding**: Gradient backgrounds matching chakra energy themes
- **Responsive Layout**: Fixed positioning with mobile-friendly sizing

## Step 5: Implementation & Deployment

### Required Dependencies

- **Core React**: React 18+ with TypeScript support
- **Animation**: Framer Motion for advanced animations
- **Icons**: Lucide React for consistent iconography
- **Styling**: Tailwind CSS with forms plugin for enhanced form styling
- **Utilities**: clsx for conditional styling
- **Notifications**: React Hot Toast for user feedback
- **Build Tools**: Vite with TypeScript and PostCSS support

### Tailwind CSS Configuration

- **Chakra Color System**: Extended color palette with 7 chakra-based HSL colors
- **Typography**: Inter for body text, Poppins for headings
- **Backdrop Blur**: Extended blur utilities from xs (2px) to 3xl (64px)
- **Custom Animations**: Float, liquid flow, chakra pulse, glass shimmer, and shake
- **Forms Plugin**: Enhanced form styling with Tailwind Forms

### Environment Variables

- **API Configuration**: Base URLs for production, staging, and development environments
- **Demo Credentials**: Pre-configured admin email and password for demo access
- **Feature Flags**: Toggle switches for dashboard preview, chakra animations, and environment selector

### Key Features Summary

1. **One-Click Demo Login**: Instant authentication with pre-configured admin credentials
2. **Environment Switching**: Toggle between production, staging, and development APIs
3. **Real-time Dashboard Preview**: Live data cards showing user metrics
4. **Liquid Glassmorphism**: iOS 26-inspired visual effects with backdrop blur
5. **Chakra Energy Animations**: Floating orbs representing the 7 chakras
6. **Responsive Design**: Mobile-first approach with touch-friendly interactions
7. **Accessibility**: WCAG 2.1 AA compliant with keyboard navigation
8. **Error Handling**: Graceful error states with visual feedback
9. **Loading States**: Smooth transitions and loading indicators
10. **Security**: Secure token storage and automatic session management

### Success Metrics

- **Demo Conversion Rate**: Track how many users try the demo login
- **Authentication Success Rate**: Monitor API login success/failure rates
- **User Engagement**: Time spent on login page and dashboard preview interaction
- **Performance**: Page load times and animation smoothness
- **Accessibility Score**: Lighthouse accessibility audit results
- **Cross-browser Compatibility**: Testing across major browsers and devices

## Complete Admin Portal Architecture

### Admin Portal Pages & Navigation Structure

Based on the comprehensive admin portal design, the complete application will include the following pages and navigation structure:

#### Main Navigation (Liquid Glass Floating Pill)

- **Fixed positioning**: Top-center floating navigation with glassmorphism effects
- **Navigation items**: Dashboard, Users, Practitioners, Bookings, Products, Moderation, Analytics, Settings, Audit Logs, Admin Users
- **Icon integration**: Lucide React icons for each navigation item
- **Smooth animations**: Entrance animations with Framer Motion
- **Responsive design**: Adaptive spacing and sizing for mobile devices
- **Active states**: Visual indicators for current page with chakra energy effects

#### Page Structure Overview

**1. Dashboard Page (`/admin/dashboard`)**

- Real-time metrics cards (users, practitioners, bookings, revenue)
- Activity timeline with chakra energy indicators
- Quick action buttons with glassmorphism effects
- System health monitoring with animated status indicators
- Recent activity feed with liquid glass containers

**2. User Management (`/admin/users`)**

- Searchable user table with liquid glass data cards
- Advanced filtering (role, status, date range, verification)
- Bulk actions with confirmation modals
- User detail modal with glassmorphism overlay
- User activity timeline with chakra energy flow

**3. Practitioner Management (`/admin/practitioners`)**

- Verification queue with priority indicators
- Practitioner profile cards with glassmorphism
- Specialties and certifications management
- Revenue analytics per practitioner
- Approval workflow with animated state transitions

**4. Booking Management (`/admin/bookings`)**

- Calendar view with liquid glass event cards
- Booking status pipeline with chakra color coding
- Conflict resolution interface
- Payment status tracking
- Automated reminder system controls

**5. Product Management (`/admin/products`)**

- Product catalog with glassmorphism grid
- Category management with hierarchical view
- Inventory tracking with real-time updates
- Product approval workflow
- Sales analytics with animated charts

**6. Content Moderation (`/admin/moderation`)**

- Review moderation queue with priority sorting
- Reported content dashboard
- Automated flagging system controls
- Moderation history with audit trail
- Content approval workflows

**7. Analytics Dashboard (`/admin/analytics`)**

- Interactive charts with chakra energy themes
- User behavior analytics with heatmaps
- Revenue analytics with trend indicators
- Export functionality with progress indicators
- Custom date range selectors

**8. System Settings (`/admin/settings`)**

- Tabbed settings interface with glassmorphism
- Real-time configuration validation
- Environment-specific settings
- Security policy management
- Email template customization

**9. Audit Logs (`/admin/audit`)**

- Searchable log table with advanced filtering
- Action timeline with visual indicators
- Security event monitoring
- Export and archiving functionality
- Real-time log streaming

**10. Admin User Management (`/admin/admins`)** (SuperAdmin only)

- Admin user creation and management
- Role and permission assignment
- Session monitoring and forced logout
- Two-factor authentication setup
- Admin activity monitoring

### Core Components Architecture

#### 1. Liquid Glass Navigation Pill

- **Background**: Linear gradient with semi-transparent white overlay
- **Backdrop filter**: 20px blur with 180% saturation for glassmorphism effect
- **Border styling**: 1px solid white with 20% opacity and 50px border radius
- **Shadow effects**: Multi-layer box shadows with inset highlights
- **Hover animations**: Vertical lift with enhanced shadow depth
- **Smooth transitions**: Cubic-bezier easing for natural movement

#### 2. Data Table Component

- **Generic TypeScript interface**: Supports any data type with flexible column definitions
- **Glassmorphism container**: Glass card wrapper with overflow handling
- **Advanced filtering**: Multi-field filter system with real-time updates
- **Pagination controls**: Page size selection and navigation with loading states
- **Action buttons**: Row-level and bulk actions with permission checking
- **Loading states**: Skeleton loading animations during data fetching
- **Responsive design**: Horizontal scrolling on mobile with touch-friendly controls

#### 3. Metric Cards with Chakra Energy

- **Glassmorphism design**: Transparent cards with backdrop blur and subtle borders
- **Chakra energy orbs**: Animated floating orbs representing different chakra types
- **Trend indicators**: Visual arrows and percentage changes with color coding
- **Icon integration**: Gradient backgrounds with Lucide React icons
- **Loading states**: Pulse animations with skeleton placeholders
- **Hover effects**: Subtle scale animations with Framer Motion
- **Value formatting**: Automatic number localization and string handling

#### 4. Modal System with Glassmorphism

- **Overlay system**: Full-screen backdrop with blur effects and click-to-close
- **Size variants**: Small, medium, large, and extra-large modal sizes
- **Chakra integration**: Energy orbs positioned at modal corners
- **Animation system**: Scale and opacity transitions with AnimatePresence
- **Header design**: Title with close button and subtle border separator
- **Content area**: Flexible children rendering with consistent padding
- **Accessibility**: Keyboard navigation and focus management

### Role-Based Access Control Implementation

#### Permission Hook

- **User context integration**: Access current user data and permissions
- **Permission checking**: Validate individual permissions against user roles
- **Role validation**: Check if user has specific admin role
- **Bulk permission check**: Validate multiple permissions simultaneously
- **Memoized callbacks**: Optimized performance with useCallback hooks

```

#### Protected Route Component
- **Access control wrapper**: Protects routes based on permissions and roles
- **Flexible requirements**: Support for both role-based and permission-based access
- **Fallback handling**: Custom fallback components for access denied scenarios
- **Performance optimization**: Memoized access calculations
- **TypeScript interface**: Strongly typed props for better development experience

### Advanced Features Implementation

#### Real-time Updates with WebSocket
- **WebSocket connection**: Persistent connection to real-time API endpoints
- **Connection status**: Track connection state with visual indicators
- **Data synchronization**: Automatic updates for dashboard metrics
- **Error handling**: Reconnection logic and connection failure management
- **Cleanup management**: Proper WebSocket closure on component unmount
```

#### Bulk Actions System
- **Selection management**: Track and display selected items count
- **Action buttons**: Configurable bulk actions with icon and label support
- **Variant styling**: Different button styles for danger and normal actions
- **Animation system**: Smooth entrance animations with Framer Motion
- **Conditional rendering**: Only show when items are selected
- **Flexible actions**: Support for custom action handlers and confirmation dialogs

### Complete TypeScript Interfaces

- **AdminUser**: User profile with role, permissions, and activity tracking
- **DashboardMetrics**: Real-time metrics with growth percentages
- **FilterState**: Advanced filtering with search, status, role, and date range
- **PaginationState**: Page navigation with size and total count
- **TableAction**: Row-level actions with permissions and variants
- **BulkAction**: Multi-item operations with confirmation dialogs
- **ChakraType**: Seven chakra energy types for theming
- **ChakraEnergyOrbProps**: Animated orb configuration with size and intensity

This comprehensive architecture provides everything needed to build a sophisticated, role-based admin portal with liquid glassmorphism design, chakra energy theming, and complete CRUD functionality for all admin operations.

### Component Layout

```jsx
<div className="min-h-screen bg-gradient-to-br from-gray-900 via-purple-900 to-violet-900 flex items-center justify-center p-4">
  {/* Floating Energy Orbs Background */}
  <div className="absolute inset-0 overflow-hidden">
    <div className="chakra-orb chakra-orb-1" />
    <div className="chakra-orb chakra-orb-2" />
    <div className="chakra-orb chakra-orb-3" />
  </div>
  
  {/* Main Login Card */}
  <div className="glass-card w-full max-w-md p-8 relative z-10">
    {/* Klear Karma Logo */}
    <div className="text-center mb-8">
      <h1 className="text-3xl font-bold bg-gradient-to-r from-purple-400 to-pink-400 bg-clip-text text-transparent">
        Klear Karma
      </h1>
      <p className="text-gray-300 mt-2">Admin Portal</p>
    </div>
  
    {/* Demo Login Button - Prominent */}
    <button 
      onClick={handleDemoLogin}
      className="demo-button w-full py-4 px-6 rounded-2xl text-white font-semibold mb-6 transition-all duration-300 hover:scale-105 hover:shadow-2xl"
    >
      <span className="flex items-center justify-center gap-2">
        <Sparkles className="w-5 h-5" />
        Try Demo Admin Access
        <ArrowRight className="w-5 h-5" />
      </span>
    </button>
  
    {/* Divider */}
    <div className="relative my-6">
      <div className="absolute inset-0 flex items-center">
        <div className="w-full border-t border-gray-600" />
      </div>
      <div className="relative flex justify-center text-sm">
        <span className="px-2 bg-gray-900 text-gray-400">or login with credentials</span>
      </div>
    </div>
  
    {/* Regular Login Form */}
    <form onSubmit={handleRegularLogin}>
      {/* Email Input */}
      {/* Password Input */}
      {/* Login Button */}
    </form>
  </div>
</div>
```

## Step 3: Animation System & Micro-interactions

### Chakra Energy Animations

```css
/* Floating Chakra Orbs */
@keyframes chakra-float {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(180deg); }
}

@keyframes energy-pulse {
  0%, 100% { opacity: 0.3; transform: scale(1); }
  50% { opacity: 0.8; transform: scale(1.1); }
}

@keyframes gradient-shift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.chakra-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(1px);
  animation: chakra-float 6s ease-in-out infinite;
}

.chakra-orb-1 {
  width: 100px;
  height: 100px;
  background: radial-gradient(circle, hsl(var(--chakra-crown)) 0%, transparent 70%);
  top: 20%;
  left: 10%;
  animation-delay: 0s;
}

.chakra-orb-2 {
  width: 150px;
  height: 150px;
  background: radial-gradient(circle, hsl(var(--chakra-heart)) 0%, transparent 70%);
  top: 60%;
  right: 15%;
  animation-delay: 2s;
}

.chakra-orb-3 {
  width: 80px;
  height: 80px;
  background: radial-gradient(circle, hsl(var(--chakra-throat)) 0%, transparent 70%);
  bottom: 30%;
  left: 20%;
  animation-delay: 4s;
}
```

### Button Hover Effects

```css
.demo-button {
  position: relative;
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.demo-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s;
}

.demo-button:hover::before {
  left: 100%;
}

.demo-button:hover {
  transform: translateY(-2px) scale(1.02);
  box-shadow: 
    0 0 30px hsla(var(--chakra-crown), 0.6),
    0 0 60px hsla(var(--chakra-third-eye), 0.3),
    0 20px 40px rgba(0, 0, 0, 0.3);
}
```

## Step 4: Data Integration & Dashboard Preview

### Admin Dashboard Data Fetching

```typescript
interface AdminDashboardData {
  users: {
    total: number;
    active: number;
    newToday: number;
    growth: number;
  };
  practitioners: {
    total: number;
    verified: number;
    pending: number;
  };
  bookings: {
    total: number;
    completed: number;
    upcoming: number;
    todayCount: number;
  };
  revenue: {
    total: number;
    thisMonth: number;
    growth: number;
  };
}

const fetchDashboardData = async (token: string): Promise<AdminDashboardData> => {
  const response = await fetch('https://api.klearkarma.life/api/v1/admin/dashboard', {
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json',
      'X-API-Version': '1.0'
    }
  });
  
  const data = await response.json();
  return data.data;
};
```

### Dashboard Preview Cards

```jsx
const DashboardPreview = ({ data }: { data: AdminDashboardData }) => (
  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mt-8">
    <div className="glass-card p-6">
      <div className="flex items-center justify-between">
        <div>
          <p className="text-gray-400 text-sm">Total Users</p>
          <p className="text-2xl font-bold text-white">{data.users.total.toLocaleString()}</p>
          <p className="text-green-400 text-sm">+{data.users.growth}% growth</p>
        </div>
        <Users className="w-8 h-8 text-purple-400" />
      </div>
    </div>
  
    <div className="glass-card p-6">
      <div className="flex items-center justify-between">
        <div>
          <p className="text-gray-400 text-sm">Practitioners</p>
          <p className="text-2xl font-bold text-white">{data.practitioners.total}</p>
          <p className="text-blue-400 text-sm">{data.practitioners.verified} verified</p>
        </div>
        <Heart className="w-8 h-8 text-pink-400" />
      </div>
    </div>
  
    <div className="glass-card p-6">
      <div className="flex items-center justify-between">
        <div>
          <p className="text-gray-400 text-sm">Bookings Today</p>
          <p className="text-2xl font-bold text-white">{data.bookings.todayCount}</p>
          <p className="text-yellow-400 text-sm">{data.bookings.total} total</p>
        </div>
        <Calendar className="w-8 h-8 text-yellow-400" />
      </div>
    </div>
  
    <div className="glass-card p-6">
      <div className="flex items-center justify-between">
        <div>
          <p className="text-gray-400 text-sm">Revenue</p>
          <p className="text-2xl font-bold text-white">${data.revenue.thisMonth.toLocaleString()}</p>
          <p className="text-green-400 text-sm">+{data.revenue.growth}% this month</p>
        </div>
        <DollarSign className="w-8 h-8 text-green-400" />
      </div>
    </div>
  </div>
);
```

## Step 5: Implementation & Deployment

### Required Dependencies

- **React 18+**: Core framework with TypeScript support
- **React Router DOM**: Client-side routing
- **Lucide React**: Icon library
- **Tailwind CSS**: Utility-first styling
- **Framer Motion**: Animation library

### Tailwind Configuration

- **Content paths**: All TypeScript/JSX files in src directory
- **Extended colors**: Chakra-based color system with 7 energy centers
- **Typography**: Inter for body text, Poppins for headings
- **Backdrop blur**: Extended blur utilities for glassmorphism
- **Plugins**: Forms plugin for enhanced form styling

### Environment Variables

- **API Base URL**: Production API endpoint configuration
- **Demo Credentials**: Pre-configured admin login for demonstration
- **Feature Flags**: Environment-specific feature toggles

### Key Features to Implement

1. **Auto-login Demo Button**: Prominent glassmorphism button with chakra energy effects
2. **Responsive Design**: Mobile-first approach with fluid layouts
3. **Loading States**: Smooth transitions with chakra-themed spinners
4. **Error Handling**: Graceful error states with retry mechanisms
5. **Dashboard Preview**: Real-time data visualization with animated counters
6. **Security**: Proper token management and secure API calls
7. **Accessibility**: WCAG 2.1 AA compliance with keyboard navigation
8. **Performance**: Optimized bundle size and lazy loading

### Success Metrics

- Demo login completion rate > 95%
- Page load time < 2 seconds
- Mobile responsiveness across all devices
- Accessibility score > 90%
- User engagement with dashboard features

---

**Implementation Note**: This prompt is designed for platforms like v0.dev and Lovable.dev that can generate complete, production-ready components with integrated functionality. The design emphasizes the "liquid glassmorphism" aesthetic while maintaining Klear Karma's spiritual and healing-focused brand identity.