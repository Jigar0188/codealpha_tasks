# ImageGallery

A premium, interactive image gallery with advanced filtering, search, and lightbox functionality.

## Features

- **Responsive Design**: Beautiful gradient-based UI that works on all devices
- **Image Categories**: Filter images by category (Nature, People, Technology, Urban)
- **Search Functionality**: Real-time search to find images by alt text
- **Lightbox Viewer**: Click any image to open a fullscreen lightbox
- **Keyboard Navigation**:
  - `Arrow Right` - Next image
  - `Arrow Left` - Previous image
  - `Escape` - Close lightbox
- **Image Counter**: Displays current viewing position and total filtered images
- **Active Filter Display**: Shows which category filter is currently active

## Project Structure

```
imgallery/
├── index.html       # HTML structure with gallery markup
├── style.css        # Styling with gradients and animations
├── script.js        # Gallery functionality and interactions
├── images/          # Directory containing gallery images
└── README.md        # This file
```

## File Descriptions

### index.html

Contains the page structure including:

- Header with title and tagline
- Search input field
- Filter buttons for categories
- Gallery grid with images
- Lightbox modal for image viewing

### style.css

Provides styling for:

- Gradient background themes
- Responsive gallery grid (CSS Grid)
- Smooth transitions and hover effects
- Lightbox styling
- Mobile-responsive design

### script.js

Implements functionality for:

- Lightbox open/close and navigation
- Image filtering by category
- Real-time search
- Keyboard event handling
- Image counter updates

## Getting Started

1. Add your images to the `images/` folder
2. Update `index.html` with your image filenames and categories
3. Open `index.html` in a web browser
4. Use the filters and search to browse images
5. Click any image to open the lightbox viewer

## Image Categories

The gallery supports the following categories:

- **nature** - Landscape and nature photography
- **people** - People and portrait photography
- **tech** - Technology and conference photos
- **urban** - City and urban landscape photography

## Browser Support

Works on all modern browsers that support:

- CSS Grid
- ES6 JavaScript
- CSS Gradients
- Flexbox

## Customization

- Modify the gradient colors in `style.css` (header and body backgrounds)
- Add new filter categories by adding buttons in `index.html` and corresponding `data-category` attributes to images
- Adjust the grid layout by modifying the `.gallery` CSS in `style.css`

## License

Free to use and modify for personal or commercial projects.
