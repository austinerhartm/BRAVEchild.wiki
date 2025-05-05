# Homepage.js Documentation

## Overview
* Displays information about the charity through text and images.
* Houses links for login, create user, and donations via the navbar.

---
# Homepage
Homepage for BRAVE child donation webpage

### Homepage.js

[Homepage.js Documentation](https://github.com/austinerhartm/BRAVEchild/wiki/Homepage.js)

- Allows the user to see information about the charity
- Provides links to create an account, login, or donate
- Houses pictures that show the equine services and contact info

## Structure

### Components
- **Navigation Bar**
  - Fixed positioning
  - Logo and menu items
  - Responsive design

### Main Sections
1. **Who We Are**
  - Mission statement
  - Brief description of how BRAVE Child helps

2. **Hippotherapy Section**
  - Houses information about Hippotherapy and how it helps.
  - Picture of hippotherapy being applied as a service.

3. **Equine Therapy Section**
  - Houses information on Equine Therapy and what it offers.
  - Provides an image of Equine Therapy being used to help children.

4. **How Can You Help**
  - Sponsor Section
  - Donate Section
  - Facebook Integration (QR)

## Footer
- Contact Information
- Quick Links
- Social Media Icon Integration

## Styling
- Flex-based Layouts
- Consistent color scheme 
- Interactive buttons

---

## Usage of custom images single/multiple
- To follow better coding practices, avoid placing images in public folders.

```jsx
import ImportedPicVariableName from "/YourPathToImportedPic"

function Homepage() {
   return (
     <div className="YourClassName">
        <img src="/YourImportedPic.jpg" alt="refName" />
        <img src="/YourSecondImportedPic.jpg" alt="refName" />
     </div>
   );
}


