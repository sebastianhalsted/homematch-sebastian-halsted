[README.md](https://github.com/user-attachments/files/26959158/README.md)
# HomeMatch - Find Your Perfect Roommate 🏠

A Tinder-like apartment swipe and roommate matching web application. Built with vanilla HTML, CSS, and JavaScript.

## Features

✨ **Swipe Apartments** - Browse apartments with Tinder-like swiping (Like/Nope)
🔍 **Explore & Filter** - Filter by price, size, and amenities
❤️ **Liked Apartments** - View all your liked apartments
💬 **Chat** - Message interested roommates for your liked apartments
👤 **User Profile** - Create profile with personality questions

## File Structure

```
📁 HomeMatch Files
├── 📄 index.html      - Main HTML file with all page layouts
├── 📄 styles.css      - Complete styling (green & white theme)
├── 📄 script.js       - All JavaScript functionality
├── 📄 data.js         - 21 apartment listings + personality questions
└── 📄 README.md       - This file
```

## How to Use

### Option 1: Open Directly in Browser (Easiest)
1. Locate the `index.html` file in this folder
2. Double-click `index.html` to open in your default browser
3. Done! The app is ready to use

### Option 2: Use a Local Server (Recommended)

**Windows PowerShell:**
```powershell
# Navigate to the folder
cd "c:\Users\sebas\OneDrive\Skrivebord\vs code"

# Start a simple server
python -m http.server 8000
# or
npx http-server
```

Then open: `http://localhost:8000` or `http://localhost:8080` in your browser

## How It Works

### 1. **Swipe Page** (Default)
   - View apartments one at a time
   - Browse images with arrow buttons and thumbnails
   - See key details: price, size, bedrooms, bathrooms, furnished status
   - **Like** apartments to save them or **Nope** to skip
   - Swipe count shows progress (1 of 21, etc.)

### 2. **Explore Page**
   - View all apartments in a grid
   - Filter by:
     - Price range (0 - 30,000 DKK)
     - Minimum size (0 - 200 m²)
   - Results update in real-time as you adjust sliders

### 3. **Liked Apartments**
   - See all apartments you've liked
   - Click any apartment to view more details
   - Liked apartments are saved in browser storage

### 4. **Chat**
   - View interested roommates for each liked apartment
   - Send and receive messages with potential roommates
   - Mock data included for demonstration

### 5. **Profile**
   - Add your name, age, and bio
   - Answer 8 personality questions:
     - Smoking habits
     - Pets
     - Sleep schedule
     - Cooking frequency
     - Cleaning style
     - Guest frequency
     - Sharing preferences
     - Noise tolerance
   - Your profile is saved locally

## Data Persistence

All data is saved to browser's **localStorage**:
- ✅ Liked apartments
- ✅ User profile info
- ✅ Personality question answers
- ✅ Current position in app

Data persists even after closing the browser!

## Apartments Included

21 real Copenhagen & Denmark apartments with:
- Realistic prices (7,500 - 18,500 DKK/month)
- Accurate sizes (42 - 140 m²)
- Real neighborhoods (Nørrebro, Vesterbro, Ørestad, Amager, etc.)
- Multiple images from Unsplash
- Detailed descriptions and amenities

Examples:
- Modern 2BR Downtown (12,500 DKK)
- Cozy 1BR Vesterbro (9,500 DKK)
- Spacious 3BR Ørestad (15,000 DKK)
- Luxury Penthouse Kongens Nytorv (18,500 DKK)
- And 17 more!

## Customization

### Change Theme Colors
Open `styles.css` and replace color codes:
```css
/* Find and replace */
#16a34a   /* Green - Replace with your color */
#ef4444   /* Red (NOPE button) */
```

Example: Change to blue
```css
#007bff  /* Blue */
#dc3545  /* Red */
```

### Add More Apartments
Edit `data.js` and add to the `apartments` array:
```javascript
{
    id: '22',
    title: 'Your Apartment',
    price: 12000,
    size: 85,
    location: 'Your Location',
    bedrooms: 2,
    bathrooms: 1,
    furnished: true,
    images: [
        'https://images.unsplash.com/photo-xxxxx?w=800&h=600&fit=crop',
        'https://images.unsplash.com/photo-yyyyy?w=800&h=600&fit=crop'
    ],
    description: 'Description here',
    amenities: ['WiFi', 'Garden', 'Parking']
}
```

### Change Personality Questions
Edit `data.js` in the `personalityQuestions` array

## Browser Compatibility

✅ Works in all modern browsers:
- Chrome/Chromium (all versions)
- Firefox (all versions)
- Safari (all versions)
- Edge (all versions)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Technical Details

- **No Backend Required** - Pure frontend application
- **No Build Process** - Just open and use
- **Responsive Design** - Works on desktop, tablet, and mobile
- **localStorage** - Data persists locally in browser
- **Vanilla JavaScript** - No frameworks or dependencies needed
- **HTML5/CSS3** - Modern web standards

## Tips & Tricks

💡 **First Time Using the App?**
1. Start on Swipe page to browse apartments
2. Like apartments that interest you
3. Go to Explore to filter by your preferences
4. Check Liked to see all saved apartments
5. Set up your Profile with personality questions
6. Check Chat to view interested roommates

💡 **Reset All Data**
- Open DevTools (Press F12)
- Go to Console tab
- Type: `localStorage.clear()`
- Press Enter

💡 **Export Your Profile**
- Open DevTools (Press F12)
- Go to Console tab
- Type: `copy(localStorage.getItem('homematchState'))`
- Paste in a text editor to save

💡 **Change Starting Apartment**
- Edit `script.js`
- Find: `currentApartmentIndex: 0`
- Change `0` to any number (0-20)

## Future Enhancements

🚀 Could add:
- Backend API integration
- Real apartment data from Danish websites
- Real user authentication and messaging
- Google Maps integration
- Video tours
- Payment processing
- Rating system
- Advanced matching algorithm

## Credits

- **Images**: Unsplash (free stock photos)
- **Icons**: Emoji and Unicode symbols
- **Design**: Green & white minimalist theme
- **Data**: Sample apartments across Copenhagen & Denmark

## Support

If you encounter any issues:

1. **Blank page?** Make sure all 4 files are in the same folder:
   - index.html
   - styles.css
   - script.js
   - data.js

2. **Styles not loading?** Check the browser console (F12) for errors

3. **Data not saving?** Make sure localStorage is enabled in your browser

4. **Images not showing?** Check your internet connection (images are from Unsplash)

---

**Made with ❤️ for apartment hunters and roommate matching**

Enjoy finding your perfect apartment and roommate! 🏠✨

Version 1.0 | April 2026
# homematch-1
# homematch-web
