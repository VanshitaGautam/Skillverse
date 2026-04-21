# Skill Serve - Complete Full-Stack Application

A comprehensive **Skill Serve** platform built with the MERN stack (MongoDB, Express.js, Node.js, EJS) featuring real-time capabilities, AI chatbot, live tracking, and complete service booking functionality.

## 🌟 Features

### Core Features
- ✅ **User Authentication** - Secure login/register for Customers, Professionals, and Admins
- ✅ **Service Booking System** - Browse, select, and book home services
- ✅ **Multi-Role Support** - Customer, Professional, and Admin dashboards
- ✅ **Real-time Updates** - WebSocket integration for live updates
- ✅ **Live Tracking** - Track professional's location in real-time
- ✅ **In-app Chat** - Real-time messaging between customers and professionals
- ✅ **AI Chatbot** - Intelligent assistant for customer support
- ✅ **Wallet System** - Digital wallet for payments and refunds
- ✅ **Rating & Reviews** - Comprehensive review system with aspects
- ✅ **Coupon System** - Discount coupons and promotional offers
- ✅ **Notifications** - Real-time push and in-app notifications
- ✅ **Professional Availability** - Manage schedules and time slots
- ✅ **Payment Integration** - Multiple payment methods (Razorpay, Stripe, Wallet, Cash)
- ✅ **Image Upload** - Profile pictures and service images
- ✅ **Responsive Design** - Mobile-friendly interface

### Service Categories
- 🏠 Home Cleaning
- 💇 Salon at Home
- 🔧 Appliance Repair
- 🎨 Painting
- 🚰 Plumbing
- ⚡ Electrical Work
- 🔨 Carpentry
- 🐛 Pest Control
- ❄️ AC Repair

### Real-time Features
- 💬 **Live Chat** - Instant messaging with typing indicators
- 📍 **GPS Tracking** - Real-time professional location tracking
- 🔔 **Notifications** - Instant booking status updates
- 👥 **Online Status** - See who's online
- 🚗 **ETA Updates** - Estimated time of arrival
- ✅ **Service Status** - Live service progress updates

### AI & Automation
- 🤖 **AI Chatbot** - Automated customer support with OpenAI integration
- 🎯 **Smart Recommendations** - Service suggestions based on history
- 📊 **Analytics** - Booking trends and insights

## 🚀 Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **Socket.io** - Real-time communication
- **EJS** - Templating engine

### Frontend
- **HTML5/CSS3** - Structure and styling
- **JavaScript** - Client-side logic
- **Socket.io Client** - Real-time updates
- **Leaflet.js** - Interactive maps
- **Chart.js** - Data visualization

### Additional Technologies
- **bcryptjs** - Password hashing
- **express-session** - Session management
- **Multer** - File uploads
- **OpenAI API** - AI chatbot (optional)
- **Razorpay/Stripe** - Payment gateways (optional)
- **Nodemailer** - Email notifications (optional)
- **Twilio** - SMS notifications (optional)

## 📦 Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

### Steps

1. **Clone the repository**
```bash
git clone <repository-url>
cd skill-serve
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
```

Edit `.env` file with your configuration:
```env
MONGODB_URI=mongodb://localhost:27017/skill-serve
SESSION_SECRET=your-secret-key
PORT=3000
```

4. **Start MongoDB**
```bash
# Windows
net start MongoDB

# macOS/Linux
sudo systemctl start mongod
```

5. **Seed the database (optional)**
```bash
npm run seed
```

6. **Start the application**
```bash
# Development mode
npm run dev

# Production mode
npm start
```

7. **Access the application**
```
http://localhost:3000
```

## 🎮 Usage

### Admin Panel
- URL: `http://localhost:3000/admin`
- Create admin user via database or seed script
- Manage services, bookings, users, and coupons

### Customer Flow
1. Register/Login as customer
2. Browse services by category
3. Select service and professional
4. Choose date, time, and address
5. Apply coupon (if available)
6. Confirm booking and pay
7. Track professional in real-time
8. Chat with professional
9. Complete service and leave review

### Professional Flow
1. Register/Login as professional
2. Set availability and service categories
3. Receive booking notifications
4. Accept/reject bookings
5. Update location while en route
6. Start/complete service
7. Receive payments

## 📁 Project Structure

```
skill-serve/
├── config/
│   └── database.js          # MongoDB configuration
├── middleware/
│   ├── auth.js              # Authentication middleware
│   └── upload.js            # File upload middleware
├── models/
│   ├── User.js              # User model
│   ├── Service.js           # Service model
│   ├── Booking.js           # Booking model
│   ├── Chat.js              # Chat model
│   ├── Notification.js      # Notification model
│   ├── Review.js            # Review model
│   ├── Wallet.js            # Wallet model
│   ├── Coupon.js            # Coupon model
│   └── Location.js          # Location tracking model
├── routes/
│   ├── index.js             # Home routes
│   ├── auth.js              # Authentication routes
│   ├── services.js          # Service routes
│   ├── bookings.js          # Booking routes
│   ├── profile.js           # Profile routes
│   ├── admin.js             # Admin routes
│   ├── chat.js              # Chat routes
│   ├── notifications.js     # Notification routes
│   ├── wallet.js            # Wallet routes
│   ├── reviews.js           # Review routes
│   ├── coupons.js           # Coupon routes
│   ├── tracking.js          # Location tracking routes
│   └── chatbot.js           # AI chatbot routes
├── utils/
│   └── chatbot.js           # AI chatbot logic
├── views/
│   ├── partials/            # Reusable components
│   ├── auth/                # Auth pages
│   ├── services/            # Service pages
│   ├── bookings/            # Booking pages
│   ├── chat/                # Chat pages
│   ├── tracking/            # Tracking pages
│   ├── profile/             # Profile pages
│   └── admin/               # Admin pages
├── public/
│   ├── css/
│   │   ├── style.css        # Main styles
│   │   └── chatbot.css      # Chatbot styles
│   ├── js/
│   │   ├── main.js          # Main JavaScript
│   │   ├── socket-client.js # Socket.io client
│   │   ├── chat.js          # Chat functionality
│   │   ├── tracking.js      # Live tracking
│   │   ├── notifications.js # Notifications
│   │   └── chatbot-widget.js# Chatbot widget
│   └── images/              # Static images
├── uploads/                 # Uploaded files
├── .env.example             # Environment variables template
├── server.js                # Application entry point
├── package.json             # Dependencies
└── README.md                # This file
```

## 🔧 Configuration

### MongoDB Setup
```javascript
// config/database.js
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI);
    console.log('MongoDB connected');
  } catch (error) {
    console.error('MongoDB connection error:', error);
    process.exit(1);
  }
};
```

### WebSocket Events
The application uses Socket.io for real-time features:
- `user-connected` - User comes online
- `send-message` - Send chat message
- `location-update` - Update professional location
- `booking-update` - Booking status change
- `notification` - New notification

## 🔐 Security Features

- Password hashing with bcryptjs
- Session-based authentication
- CSRF protection
- Input validation
- File upload restrictions
- Rate limiting (optional)
- Helmet.js for HTTP headers

## 🚀 Deployment

### Heroku Deployment
```bash
heroku create your-app-name
heroku addons:create mongolab
git push heroku main
```

### Environment Variables
Set these on your hosting platform:
- `MONGODB_URI`
- `SESSION_SECRET`
- `NODE_ENV=production`

## 🧪 Testing

```bash
# Run tests
npm test

# Test specific routes
npm run test:routes

# Test WebSocket connections
npm run test:sockets
```

## 📊 Features Breakdown

### User Management
- Registration with role selection
- Email/phone verification (optional)
- Profile management
- Password reset
- Address management

### Booking System
- Service catalog
- Professional selection
- Date/time scheduling
- Address selection
- Price calculation
- Booking confirmation
- Status tracking

### Payment System
- Wallet balance
- Multiple payment methods
- Transaction history
- Refund processing
- Cashback rewards

### Communication
- Real-time chat
- File sharing
- Typing indicators
- Read receipts
- Notification system

### Professional Features
- Availability management
- Booking acceptance
- Location sharing
- Service completion
- Earnings tracking

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Authors

- Your Name - Initial work

## 🙏 Acknowledgments

- Home services industry for inspiration
- Socket.io for real-time capabilities
- OpenAI for AI integration
- The open-source community

## 📞 Support

For support, email support@example.com or create an issue in the repository.

## 🔄 Updates

### Version 1.0.0
- Initial release with all core features
- Real-time chat and tracking
- AI chatbot integration
- Wallet and payment system
- Rating and review system
- Complete admin dashboard

---

**Made with ❤️ for learning purposes**
