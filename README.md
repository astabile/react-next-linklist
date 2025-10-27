# 🔗 LinkList - Link-in-Bio Platform

A modern, full-stack link-in-bio platform similar to Linktree, built with Next.js 14 and the App Router. Create your personalized landing page with custom links, track analytics, and share your entire online presence through a single URL.

## ✨ Features

### 🎨 **Customizable Profile Pages**
- Personalized username-based URLs (`yoursite.com/username`)
- Custom avatar and cover image uploads
- Background customization (solid colors or images)
- Display name, location, and bio sections
- Responsive design for all devices

### 🔗 **Link Management**
- Add unlimited custom links with titles, subtitles, and icons
- Drag-and-drop reordering with SortableJS
- Custom icons/thumbnails for each link
- Real-time preview of your page

### 📊 **Analytics Dashboard**
- Track page views over time with interactive charts
- Monitor link clicks (total and daily)
- Click tracking per individual link
- Beautiful data visualization with Recharts

### 🔐 **Authentication & Security**
- Google OAuth integration via NextAuth.js
- Secure session management
- MongoDB-based user storage
- Protected routes and API endpoints

### ☁️ **Cloud Storage**
- AWS S3 integration for image uploads
- Optimized image delivery
- Support for avatars, cover images, and link icons

### 🎯 **User Experience**
- Server-side rendering for optimal performance
- Real-time form validation
- Toast notifications for user actions
- Clean, modern UI with TailwindCSS
- FontAwesome icons throughout

## 🛠️ Tech Stack

### **Frontend**
- **Next.js 14** - React framework with App Router
- **React 18** - UI library
- **TailwindCSS** - Utility-first CSS framework
- **FontAwesome** - Icon library
- **React Sortable** - Drag-and-drop functionality
- **Recharts** - Data visualization
- **React Hot Toast** - Notifications

### **Backend**
- **Next.js API Routes** - Serverless API endpoints
- **NextAuth.js** - Authentication solution
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **AWS S3** - Cloud file storage

### **Development**
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixes

## 📁 Project Structure

```
React-Next-Linklist/
├── src/
│   ├── actions/           # Server actions
│   │   ├── grabUsername.js
│   │   └── pageActions.js
│   ├── app/              # Next.js 14 App Router
│   │   ├── (app)/        # Authenticated app routes
│   │   │   ├── account/
│   │   │   ├── analytics/
│   │   │   └── layout.js
│   │   ├── (page)/       # Public profile pages
│   │   │   └── [uri]/
│   │   ├── (website)/    # Marketing pages
│   │   │   ├── login/
│   │   │   └── page.js
│   │   ├── api/          # API routes
│   │   │   ├── auth/
│   │   │   ├── click/
│   │   │   └── upload/
│   │   └── globals.css
│   ├── components/       # React components
│   │   ├── buttons/
│   │   ├── forms/
│   │   ├── icons/
│   │   └── layout/
│   ├── libs/            # Utilities
│   │   ├── mongoClient.js
│   │   └── upload.js
│   └── models/          # MongoDB models
│       ├── Event.js
│       ├── Page.js
│       └── User.js
├── public/              # Static assets
├── .env.local          # Environment variables
└── package.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm/yarn
- MongoDB Atlas account (or local MongoDB)
- Google Cloud Console project (for OAuth)
- AWS account with S3 bucket (for uploads)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd React-Next-Linklist
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   
   Create a `.env.local` file in the root directory:
   
   ```env
   # MongoDB Connection
   MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/linklist?retryWrites=true&w=majority
   
   # NextAuth Secret (generate with: openssl rand -base64 32)
   SECRET=your_nextauth_secret_here
   
   # Google OAuth Credentials
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret
   
   # AWS S3 Configuration
   S3_ACCESS_KEY=your_aws_access_key
   S3_SECRET_ACCESS_KEY=your_aws_secret_key
   BUCKET_NAME=your_s3_bucket_name
   
   # Application URL
   URL=http://localhost:3000/
   ```

4. **Configure Google OAuth**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project
   - Enable Google+ API
   - Create OAuth 2.0 credentials
   - Add authorized redirect URI: `http://localhost:3000/api/auth/callback/google`

5. **Configure AWS S3**
   - Create an S3 bucket in AWS Console
   - Create an IAM user with S3 access
   - Set bucket policy for public read access
   - Save access keys

6. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

7. **Open your browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📝 Usage

1. **Sign up/Login** with your Google account
2. **Claim your username** on the homepage
3. **Customize your profile** in the Account page:
   - Upload avatar and cover images
   - Set display name, location, and bio
   - Choose background color or image
4. **Add your links** with titles, descriptions, and icons
5. **Reorder links** by dragging and dropping
6. **Share your page** at `yoursite.com/username`
7. **Track analytics** to see views and clicks

## 🔑 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `MONGO_URI` | MongoDB connection string | ✅ Yes |
| `SECRET` | NextAuth.js secret key | ✅ Yes |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID | ✅ Yes |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret | ✅ Yes |
| `S3_ACCESS_KEY` | AWS S3 access key | ✅ Yes |
| `S3_SECRET_ACCESS_KEY` | AWS S3 secret key | ✅ Yes |
| `BUCKET_NAME` | AWS S3 bucket name | ✅ Yes |
| `URL` | Base application URL | ✅ Yes |

## 🏗️ Key Features Implementation

### **Server Actions**
Uses Next.js 14 Server Actions for form submissions and data mutations, providing a seamless user experience without client-side JavaScript complexity.

### **Route Groups**
Organized using Next.js route groups:
- `(app)` - Protected authenticated routes
- `(page)` - Public profile pages
- `(website)` - Marketing and auth pages

### **Database Models**
- **User**: Manages user accounts and authentication
- **Page**: Stores profile customization and links
- **Event**: Tracks analytics (views and clicks)

### **Image Upload Pipeline**
1. Client uploads image via form
2. Server receives file in API route
3. File streams to AWS S3
4. Returns public URL
5. URL saved in database

## 🎯 Future Enhancements

- [ ] Dark mode support
- [ ] Custom themes and templates
- [ ] Email/Password authentication
- [ ] QR code generation for profiles
- [ ] Link scheduling (publish/unpublish dates)
- [ ] Rich link embeds (video, music, etc.)
- [ ] Custom domains
- [ ] Export analytics to CSV
- [ ] Social media integration previews
- [ ] A/B testing for link variations

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](issues).

## 👨‍💻 Author

**Alejandro Stabile**

---

⭐ If you found this project helpful, please give it a star!
