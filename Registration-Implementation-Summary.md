## Overview

The registration page allows new users to create an account with mandatory and optional fields. After successful registration, users are redirected to the login page with their email pre-filled.

## Files Created/Modified

### 1. Register View (`src/views/auth/RegisterView.vue`) ✅

- Clean, modern registration form with two-column layout
- **Mandatory fields**:
  - First Name (forename)
  - Last Name (surname)
  - Email
  - Password
  - Confirm Password
- **Optional fields**:
  - Job Title
  - Location
- Features:
  - Real-time form validation
  - Password strength requirements display
  - Success/error message alerts
  - Auto-redirect to login after successful registration
  - Responsive design (single column on mobile)

### 2. Register TypeScript (`src/views/auth/RegisterView.ts`) ✅

- Comprehensive form validation:
  - Email format validation
  - Name length validation (min 2 characters)
  - Password strength validation (min 8 chars, uppercase, lowercase, number)
  - Password confirmation matching
- Integration with `AuthService.register()`
- Creates `Profile` object with provided fields
- Automatic redirect to login page with email pre-filled
- Error handling and user feedback

### 3. Register CSS (`src/views/auth/RegisterView.css`) ✅

- Gradient background matching login page
- Two-column grid layout for form fields
- Responsive breakpoints for mobile devices
- Smooth transitions and hover effects
- Password requirements display box
- Success/error alert styling

### 4. Updated Login View ✅

- Added support for registration redirect
- Displays success message when redirected from registration
- Auto-fills email from query params
- Success message auto-dismisses after 5 seconds

## Field Specifications

### Mandatory Fields

```typescript
{
  email: string // Email format validation
  forename: string // Min 2 characters
  surname: string // Min 2 characters
  password: string // Min 8 chars, must include uppercase, lowercase, and number
}
```

### Optional Fields

```typescript
{
  jobTitle?: string     // No validation
  location?: string     // No validation
}
```

## Password Requirements

Users must create a password that contains:

- ✓ At least 8 characters
- ✓ At least one uppercase letter
- ✓ At least one lowercase letter
- ✓ At least one number

## User Flow

### Registration Flow

1. User navigates to `/auth/register`
2. User fills out the registration form
3. Form validates all inputs client-side
4. On submit, `AuthService.register()` is called with Profile data
5. On success:
   - Success message displayed
   - After 2 seconds, redirects to `/auth/login?registered=true&email={email}`
6. On error:
   - Error message displayed
   - Form remains filled for corrections

### Login After Registration

1. User is redirected to login page
2. Green success banner appears: "Account created successfully!"
3. Email field is pre-filled with registration email
4. User enters password and clicks login
5. User is authenticated and redirected to dashboard

## API Integration

### Registration Endpoint

- **Endpoint**: `POST /api/register`
- **Request Body**:
  ```json
  {
    "email": "user@example.com",
    "forename": "John",
    "surname": "Doe",
    "password": "SecurePass123",
    "jobTitle": "Software Engineer", // optional
    "location": "New York, USA" // optional
  }
  ```
- **Success Response**: `200 OK` (no body)
- **Error Response**:
  ```json
  {
    "message": "Error description"
  }
  ```

## Form Validation Rules

### Email

- Required field
- Must match email format: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`

### First Name & Last Name

- Required fields
- Minimum 2 characters each

### Password

- Required field
- Minimum 8 characters
- Must contain at least one uppercase letter
- Must contain at least one lowercase letter
- Must contain at least one number
- Regex: `/(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/`

### Confirm Password

- Required field
- Must exactly match the password field

### Job Title & Location

- Optional fields
- No validation requirements

## UI Features

### Visual Feedback

- ✓ Field-level error messages below each input
- ✓ Success alert with checkmark icon
- ✓ Error alert with warning icon
- ✓ Loading states during submission
- ✓ Disabled inputs during API call
- ✓ Password requirements info box

### Responsive Design

- Desktop: Two-column layout for name and password fields
- Mobile (< 640px): Single column layout for all fields
- Card max-width: 600px
- Proper padding and spacing adjustments

### Accessibility

- Proper label associations with `for` attributes
- Required field indicators (red asterisk)
- Optional field indicators (gray text)
- Autocomplete attributes for better UX
- Semantic HTML structure

## Testing Checklist

- [ ] Submit with empty fields (should show all errors)
- [ ] Submit with invalid email format
- [ ] Submit with names < 2 characters
- [ ] Submit with weak password (< 8 chars)
- [ ] Submit with password missing uppercase/lowercase/number
- [ ] Submit with non-matching passwords
- [ ] Submit with valid data (should succeed)
- [ ] Check redirect to login with pre-filled email
- [ ] Check success message appears on login page
- [ ] Test responsive layout on mobile devices
- [ ] Test disabled state during submission
- [ ] Test optional fields (can be empty)

## Next Steps

The registration page is fully functional! Additional features to consider:

1. **Email Verification**: Send verification email after registration
2. **Terms & Conditions**: Add checkbox for accepting terms
3. **Password Visibility Toggle**: Add eye icon to show/hide password
4. **Social Login**: Add OAuth options (Google, GitHub, etc.)
5. **Profile Picture**: Add avatar upload during registration
6. **Username Field**: Add username in addition to email
7. **Captcha**: Add reCAPTCHA to prevent bot registrations
8. **Password Strength Meter**: Visual indicator of password strength
9. **Analytics**: Track registration completion rates

## Notes

- Password validation is intentionally strict to ensure account security
- The 2-second delay before redirect allows users to see the success message
- Email is passed via query params for better UX (pre-filled login)
- Success banner auto-dismisses after 5 seconds to avoid clutter
- All validation is client-side first, with server-side validation as backup