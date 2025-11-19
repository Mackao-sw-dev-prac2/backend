# Backend Deployment Guide - Render

## ✅ Pre-Deployment Checklist

- [x] Added `start` script to package.json
- [x] Updated CORS configuration
- [ ] Create MongoDB Atlas database
- [ ] Deploy to Render
- [ ] Configure environment variables
- [ ] Update frontend API URL

## 🚀 Step-by-Step Deployment

### **Step 1: Create MongoDB Atlas Database**

1. Go to https://www.mongodb.com/cloud/atlas
2. Sign up or log in
3. Click "Build a Database"
4. Choose "FREE" (M0) tier
5. Select a cloud provider and region (closest to you)
6. Click "Create Cluster"
7. **Create Database User:**
   - Click "Database Access" in left sidebar
   - Click "Add New Database User"
   - Username: `admin` (or your choice)
   - Password: Generate a secure password (save it!)
   - User Privileges: "Atlas admin"
   - Click "Add User"
8. **Allow Network Access:**
   - Click "Network Access" in left sidebar
   - Click "Add IP Address"
   - Click "Allow Access from Anywhere" (0.0.0.0/0)
   - Click "Confirm"
9. **Get Connection String:**
   - Click "Database" in left sidebar
   - Click "Connect" on your cluster
   - Click "Connect your application"
   - Copy the connection string (looks like):
     ```
     mongodb+srv://admin:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
     ```
   - Replace `<password>` with your actual password
   - Add database name before the `?`:
     ```
     mongodb+srv://admin:yourpassword@cluster0.xxxxx.mongodb.net/eventtickets?retryWrites=true&w=majority
     ```

### **Step 2: Deploy to Render**

1. **Go to Render:**
   - Visit: https://render.com
   - Sign up or log in with GitHub

2. **Create New Web Service:**
   - Click "New +" → "Web Service"
   - Connect your GitHub account if not already connected
   - Select your backend repository: `popochangli/DEVPRAC2-BACKEND`
   - Click "Connect"

3. **Configure Service:**
   - **Name:** `eventtickets-backend` (or your choice)
   - **Region:** Choose closest to you
   - **Branch:** `main`
   - **Root Directory:** Leave empty
   - **Runtime:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** `Free`

4. **Add Environment Variables:**
   Click "Advanced" → "Add Environment Variable" and add these:

   ```
   NODE_ENV=production
   PORT=10000
   MONGO_URI=mongodb+srv://admin:yourpassword@cluster0.xxxxx.mongodb.net/eventtickets?retryWrites=true&w=majority
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production_12345
   JWT_EXPIRE=30d
   FRONTEND_URL=https://your-frontend-app.vercel.app
   ```

   **Important:**
   - Replace `MONGO_URI` with your actual MongoDB connection string
   - Change `JWT_SECRET` to a random secure string
   - You'll update `FRONTEND_URL` after deploying frontend

5. **Deploy:**
   - Click "Create Web Service"
   - Wait 5-10 minutes for deployment
   - Your backend will be live at: `https://eventtickets-backend.onrender.com`

### **Step 3: Test Backend**

1. **Check API Health:**
   - Visit: `https://your-backend-url.onrender.com/api-docs`
   - You should see Swagger documentation

2. **Test Registration:**
   ```bash
   curl -X POST https://your-backend-url.onrender.com/api/v1/auth/register \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Test User",
       "email": "test@example.com",
       "password": "password123",
       "role": "member"
     }'
   ```

### **Step 4: Deploy Frontend to Vercel**

1. **Go to Vercel:**
   - Visit: https://vercel.com
   - Sign in with GitHub

2. **Import Frontend Repository:**
   - Click "Add New..." → "Project"
   - Select your frontend repository
   - Click "Import"

3. **Configure:**
   - **Framework Preset:** Next.js (auto-detected)
   - **Root Directory:** `./`
   - **Build Command:** `npm run build`
   - **Output Directory:** `.next`

4. **Add Environment Variable:**
   - Click "Environment Variables"
   - Add:
     ```
     Name: NEXT_PUBLIC_API_URL
     Value: https://your-backend-url.onrender.com/api/v1
     ```
   - Replace with your actual Render backend URL

5. **Deploy:**
   - Click "Deploy"
   - Wait 2-3 minutes
   - Your frontend will be live at: `https://your-app.vercel.app`

### **Step 5: Update Backend CORS**

1. **Go back to Render Dashboard:**
   - Select your backend service
   - Click "Environment"
   - Update `FRONTEND_URL`:
     ```
     FRONTEND_URL=https://your-app.vercel.app
     ```
   - Click "Save Changes"
   - Service will automatically redeploy

### **Step 6: Final Testing**

1. **Visit your frontend:** `https://your-app.vercel.app`
2. **Test Registration:**
   - Click "Register"
   - Create a new account
3. **Test Login:**
   - Log in with your credentials
4. **Test Features:**
   - Browse events
   - Book a ticket
   - View QR code
   - (Admin) Scan QR code

## 🔧 Troubleshooting

### **Issue: Backend won't start**
- Check Render logs: Dashboard → Logs
- Verify all environment variables are set
- Ensure MongoDB connection string is correct

### **Issue: CORS errors**
- Verify `FRONTEND_URL` matches your Vercel URL exactly
- Check Render logs for CORS errors
- Ensure no trailing slash in URLs

### **Issue: Database connection failed**
- Verify MongoDB Atlas allows connections from anywhere (0.0.0.0/0)
- Check connection string format
- Ensure password doesn't contain special characters (or URL encode them)

### **Issue: Frontend can't connect to backend**
- Verify `NEXT_PUBLIC_API_URL` is correct
- Check browser console for errors
- Test backend API directly in browser

## 📝 Important Notes

- **Free Tier Limitations:**
  - Render free tier spins down after 15 minutes of inactivity
  - First request after spin-down takes 30-60 seconds
  - Consider upgrading for production use

- **Environment Variables:**
  - Never commit `.env` files to Git
  - Use Render/Vercel dashboards to set variables
  - Frontend variables must start with `NEXT_PUBLIC_`

- **MongoDB Atlas:**
  - Free tier has 512MB storage limit
  - Suitable for development/testing
  - Upgrade for production use

## 🎉 You're Done!

Your Event Ticketing System is now live!

- **Frontend:** https://your-app.vercel.app
- **Backend:** https://your-backend.onrender.com
- **API Docs:** https://your-backend.onrender.com/api-docs

---

**Need help?** Check the logs in Render and Vercel dashboards for error messages.
