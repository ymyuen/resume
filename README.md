# Personal Resume Website

A clean, minimalist resume website built with Tailwind CSS.

## Features

- 🎨 **Clean Design** - Light color scheme with minimalist visual experience
- 📱 **Responsive Layout** - Perfect for desktop, tablet, and mobile
- ⚡ **Fast Loading** - Uses CDN for Tailwind CSS, no build required
- 🔧 **Easy to Customize** - Clear code structure, easy to modify content
- 🌐 **Modern Fonts** - Built with Google Fonts (Inter)

## File Structure

```
personal_site/
├── index.html      # Main page file
├── resume.pdf      # Your resume PDF
└── README.md       # Documentation
```

## Quick Start

1. Simply open `index.html` in your browser to preview

## Current Content

This website contains the resume information for:
- **Name**: Yeung Ming Yuen
- **Position**: Analyst Programmer
- **Location**: Hong Kong
- **Email**: ymyuen56@gmail.com
- **Phone**: +852 90625592

### Experience
- Meta Air Labs Limited (June 2022 - December 2023)
- IDEOGRAMS (January 2022 - May 2022)
- Alliance Computer System Limited (July 2019 - December 2021)
- SHIJI Information Technology (HK) (June 2018 - May 2019)

### Education
- B.Sc. (Hons) In Information Technology - The Hong Kong Polytechnic University (GPA: 2.92)
- Higher Diploma In Computer And Information Engineering - Hong Kong Institute of Vocation Education (Distinction)

### Skills
- Programming: Python, Golang, Java, PHP
- Frontend: React.js
- Databases: PostgreSQL, MySQL, Redis
- Cloud/DevOps: AWS Media Services, AWS CloudFront, AWS S3, Docker
- Other: Kafka

### Awards
- Certificate of outstanding academic achievement (2014-2015)
- Certificate of outstanding academic achievement (2013-2014)

### Languages
- Chinese (Native)
- English (Fair)
- Putonghua (Fair)

## Customize Content

To adapt this website for your own use:

### 1. Personal Information
Update the header section with your details:

```html
<h1 class="text-3xl md:text-4xl font-bold text-gray-900 mb-2">Your Name</h1>
<p class="text-lg text-gray-600 mb-4">Your Title</p>
<a href="mailto:your.email@example.com">your.email@example.com</a>
<a href="tel:+85212345678">+852 1234 5678</a>
```

### 2. Work Experience
Copy or modify experience items in the "Working Experience" section:

```html
<div class="border-l-4 border-blue-500 pl-4">
    <h3 class="text-xl font-semibold text-gray-900">Company Name</h3>
    <span class="text-sm text-gray-500">Date Range</span>
    <p class="text-blue-600 font-medium">Job Title</p>
    <ul class="text-gray-700 space-y-2 list-disc list-inside">
        <li>Job responsibility</li>
        <li>Another responsibility</li>
    </ul>
</div>
```

### 3. Education
Update in the "Education" section:

```html
<div class="p-4 bg-gray-50 rounded-xl">
    <h3 class="text-lg font-semibold text-gray-900">Degree Name</h3>
    <p class="text-blue-600">University Name</p>
    <p class="text-sm text-gray-500 mt-1">Details</p>
</div>
```

### 4. Skills
Add or modify skill tags:

```html
<span class="px-4 py-2 bg-blue-100 text-blue-800 rounded-full text-sm">Skill Name</span>
```

Available color classes:
- `bg-blue-100 text-blue-800` - Blue
- `bg-green-100 text-green-800` - Green
- `bg-purple-100 text-purple-800` - Purple
- `bg-orange-100 text-orange-800` - Orange
- And more...

## Color Theme Customization

To change the overall color scheme, search and replace:

- Primary color: `blue-600` → `indigo-600`, `purple-600`, etc.
- Background: `bg-gray-50` → `bg-slate-50`, `bg-zinc-50`, etc.
- Text: `text-gray-900` → `text-slate-900`, `text-zinc-900`, etc.

## Deploy to GitHub Pages

1. Push files to a GitHub repository
2. Go to repository Settings → Pages
3. Select `main` branch as Source
4. Click Save
5. Your site will be live at `https://username.github.io/repository-name`

## Browser Support

- Chrome (Recommended)
- Firefox
- Safari
- Edge

## Tech Stack

- HTML5
- Tailwind CSS (via CDN)
- Google Fonts (Inter)
- SVG Icons (Heroicons)

## License

MIT License - Free to use and modify
