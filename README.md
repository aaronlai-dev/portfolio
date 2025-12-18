# 💼 Aaron Lai's Personal Portfolio

Live on: [www.aaron-lai.com](www.aaron-lai.com)

A fun, React portfolio website experimenting with Spline to create interactive 3D events.
Hosted via Vercel.

https://github.com/user-attachments/assets/01b49e68-c1f6-4f2b-80bc-1d18f9550292

## 🖌️ Key Styling Frameworks + Documentation 

[TailwindCSS](https://tailwindcss.com/)
[Shadcn](https://ui.shadcn.com/)
[Motion](https://motion.dev/docs/react-quick-start)
[Spline](https://github.com/splinetool/react-spline)

---

## 🐛 Bugs Fixed and Security Improvements (KAN-8)

### Critical Bugs Fixed

1. **Preloader Progress Bug** (`src/components/Preloader.tsx`)
   - **Issue**: Used loose equality (`==`) instead of strict equality (`===`), and missing dependency in useEffect
   - **Risk**: Progress might never exactly equal 100 due to floating-point arithmetic, causing preloader to never finish
   - **Fix**: Changed to `>=` comparison and added `progress` to dependency array
   - **Impact**: Ensures preloader always completes properly

2. **Memory Leak in IntersectionObserver** (`src/App.tsx`)
   - **Issue**: Cleanup function attempted to unobserve refs that might be null after unmount
   - **Risk**: Potential memory leaks and errors when component unmounts
   - **Fix**: Use `observer.disconnect()` instead of individual unobserve calls
   - **Impact**: Proper cleanup prevents memory leaks

3. **Invalid HTML Structure** (`src/components/Hero.tsx`, `src/components/About.tsx`)
   - **Issue**: Used `<p>` tags inside inline elements and other `<p>` tags (invalid HTML)
   - **Risk**: Browser rendering inconsistencies, accessibility issues, potential layout bugs
   - **Fix**: Replaced with `<span>` tags for inline text styling
   - **Impact**: Valid HTML structure improves cross-browser compatibility and accessibility

### Type Safety Improvements

4. **Weak Type Safety** (`src/components/About.tsx`)
   - **Issue**: Used `any` type for image state variables
   - **Risk**: Loss of type safety, potential runtime errors
   - **Fix**: Changed to `string | null` for proper typing
   - **Impact**: Better type checking and error prevention

5. **Inefficient Object Structure** (`src/components/Avatar.tsx`)
   - **Issue**: Nested refs in an object structure instead of individual refs
   - **Risk**: Unnecessary complexity, harder to maintain
   - **Fix**: Converted to individual ref declarations
   - **Impact**: Cleaner code, better performance

### Accessibility Issues Fixed

6. **Missing Alt Text for Images** (`src/components/About.tsx`)
   - **Issue**: Images missing `alt` attributes
   - **Risk**: Poor accessibility for screen readers, WCAG compliance failure
   - **Fix**: Added descriptive alt text to all images
   - **Impact**: Improved accessibility for users with disabilities

7. **Video Missing Accessibility Attributes** (`src/components/About.tsx`)
   - **Issue**: Video element missing `aria-label` and fallback content
   - **Risk**: Poor accessibility, no fallback for unsupported browsers
   - **Fix**: Added `aria-label` and fallback text
   - **Impact**: Better accessibility and graceful degradation

8. **Empty Image Sources** (`src/components/About.tsx`)
   - **Issue**: Images could have undefined/null `src` attribute
   - **Risk**: Console errors, broken image requests
   - **Fix**: Provide empty string fallback when image is null
   - **Impact**: Cleaner console, no unnecessary network requests

---

## 🔒 Potential Vulnerabilities and Recommendations

### External Dependencies

1. **Third-Party CDN for Icons** (`index.html`)
   - **Current**: Loading devicon from external CDN (`cdn.jsdelivr.net`)
   - **Risk**: CDN could be compromised, unavailable, or serve malicious content (supply chain attack)
   - **Recommendation**: Use Subresource Integrity (SRI) hashes or bundle icons locally
   - **Example SRI**: `<link rel="stylesheet" href="..." integrity="sha384-..." crossorigin="anonymous" />`

2. **External Spline Scene** (`src/components/Avatar.tsx`)
   - **Current**: Loading 3D scene from `prod.spline.design`
   - **Risk**: External service dependency, potential data leakage, availability issues
   - **Recommendation**: Consider hosting scene files on your own infrastructure if possible

### Security Headers

3. **Missing Security Headers**
   - **Risk**: No Content Security Policy (CSP), X-Frame-Options, etc.
   - **Recommendation**: Add security headers in Vercel configuration
   - **Example**: Create `vercel.json` with appropriate headers to prevent XSS and clickjacking

### Best Practices

4. **PDF Resume Hosting** (`src/components/NavBar.tsx`)
   - **Current**: Resume PDF in assets folder
   - **Note**: Ensure resume doesn't contain sensitive personal information (full address, SSN, etc.)
   - **Recommendation**: Only include professional contact information

5. **Target="_blank" Without rel="noopener"**
   - **Status**: ✅ Already properly implemented with `rel='noopener noreferrer'`
   - **Good**: This prevents potential security issues with window.opener

### Input Validation

6. **Video/Image State Management** (`src/components/About.tsx`)
   - **Current**: Cycling through predefined images on hover
   - **Note**: No external input, low risk
   - **Recommendation**: Current implementation is safe for static assets

---

## 🔧 Additional Improvements Made

- Improved React Hook dependency arrays for proper effect cleanup
- Enhanced type safety throughout components
- Fixed HTML validation errors
- Improved accessibility compliance (WCAG guidelines)
- Better error handling for media elements

---

## ✅ Testing Recommendations

1. **Lighthouse Audit**: Run accessibility and performance audits
2. **Cross-Browser Testing**: Test on Safari, Firefox, Chrome, Edge
3. **Mobile Testing**: Test touch interactions and responsive layouts
4. **Screen Reader Testing**: Verify all content is accessible
5. **Network Throttling**: Test loading behavior on slow connections

