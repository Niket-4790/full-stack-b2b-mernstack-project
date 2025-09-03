





### 2. Set Up Environment Variables  

Create a `.env` file in the root of your project and configure these variables:  

```plaintext  
PORT=8000
NODE_ENV=development
MONGO_URI="mongodb+srv://<username>:<password>@<>.mongodb.net/teamsync_db"  

SESSION_SECRET="session_secret_key"

GOOGLE_CLIENT_ID=<your-google-client-id>  
GOOGLE_CLIENT_SECRET=<your-google-client-secret>  
GOOGLE_CALLBACK_URL=http://localhost:8000/api/auth/google/callback

FRONTEND_ORIGIN=http://localhost:3000
FRONTEND_GOOGLE_CALLBACK_URL=http://localhost:3000/google/callback
```  

### 3. Run the Application  

Install dependencies and start the development server:  

```bash  
npm install  
npm run dev  
```  

Access the backend at `http://localhost:8000`.  

---

## 🌐 Deploying TeamSync  

### 1. Add Environment Variables  
Add the `.env` variables to your hosting platform (e.g., Vercel).  

### 2. Deploy  
Deploy your app using your preferred method to make it live.  

---

## 📚 Comprehensive Guide  

**🚀 Deepen Your Understanding!**  
We’ve developed an all-encompassing guide for this project that explains:  

- The architecture and design principles behind TeamSync  
- Step-by-step breakdowns of each feature  
- Advanced techniques for implementing seeding, Mongoose transactions, and performance optimizations  
- Insights into multi-tenancy and role-based permission models  
- Best practices for building scalable SaaS applications  

This guide ensures you gain a thorough understanding of every concept and feature in TeamSync, empowering you to build similar systems or expand upon this project.  

**💡 Ready to learn more?** Check out the full guide now—**[link in the description!](#)**  

---

### 📺 Like, Share & Subscribe  

Don’t miss out! **[Subscribe to the Channel](https://tinyurl.com/subcribe-to-techwithEmma)** for more amazing content and exciting projects.  

Now, let’s dive into the demo of **TeamSync**! 🚀

