# TODO - Remove Authentication from Login and Signup

## Plan:
- [x] 1. Simplify Login.tsx - remove Firebase auth, just validate and navigate
- [x] 2. Simplify Signup.tsx - remove Firebase auth, just validate and navigate
- [x] 3. Modify ProtectedRoute.tsx - remove Firebase check, allow access
- [ ] 4. Simplify AuthContext.tsx - remove Firebase dependencies

## Progress:
- [x] Login.tsx updated - removed Firebase auth, now just validates and navigates to dashboard
- [x] Signup.tsx updated - removed Firebase auth, now just validates and navigates to dashboard
- [x] ProtectedRoute.tsx updated - removed Firebase auth check, now simply renders children
