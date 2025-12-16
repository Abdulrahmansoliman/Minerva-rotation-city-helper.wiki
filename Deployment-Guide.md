# Deployment Guide

Complete guide to deploying Rotation Ready to production.

## Deployment Architecture

- **Backend**: Render (Flask API + PostgreSQL)
- **Frontend**: Vercel (React SPA)
- **Email**: Gmail SMTP with App Password

---

## Part 1: Backend Deployment (Render)

### Option A: One-Click Deploy (Recommended)

1. **Fork/Push Repository to GitHub**

2. **Go to Render Dashboard**
   - Visit [dashboard.render.com](https://dashboard.render.com)
   - Sign up or log in

3. **Create New Blueprint**
   - Click **New** → **Blueprint**
   - Connect your GitHub repository
   - Select the repository
   - Render will detect `render.yaml` and automatically create:
     - Web Service (Flask API)
     - PostgreSQL Database

4. **Configure Environment Variables**
   
   Render will prompt for these variables:

   | Variable | Value | How to Generate |
   |----------|-------|-----------------|
   | `SECRET_KEY` | Random 32-char hex | `python -c "import secrets; print(secrets.token_hex(32))"` |
   | `JWT_SECRET_KEY` | Random 32-char hex | `python -c "import secrets; print(secrets.token_hex(32))"` |
   | `MAIL_USERNAME` | Your Gmail address | `your-email@gmail.com` |
   | `MAIL_PASSWORD` | Gmail App Password | See [Gmail Setup](#gmail-setup) below |
   | `FRONTEND_URL` | Your Vercel URL | `https://your-app.vercel.app` |

5. **Deploy**
   - Click **Apply**
   - Wait 5-10 minutes for deployment
   - Your API will be live at `https://your-app.onrender.com`

---

### Option B: Manual Setup

#### 1. Create PostgreSQL Database

1. Render Dashboard → **New** → **PostgreSQL**
2. Configure:
   - **Name**: `rotation-ready-db`
   - **Database**: `rotation_ready`
   - **User**: `rotation_ready_user`
   - **Region**: Oregon (US West) or closest to you
   - **Plan**: Free
3. Click **Create Database**
4. **Copy** the **Internal Database URL** (starts with `postgresql://`)

#### 2. Create Web Service

1. Render Dashboard → **New** → **Web Service**
2. Connect GitHub repository
3. Configure:

   | Setting | Value |
   |---------|-------|
   | **Name** | `rotation-ready-api` |
   | **Region** | Same as database |
   | **Branch** | `main` |
   | **Root Directory** | `backend` |
   | **Runtime** | Python 3 |
   | **Build Command** | `pip install -r requirements.txt` |
   | **Start Command** | `gunicorn --bind 0.0.0.0:$PORT --workers 2 --threads 4 "app:create_app('production')"` |

4. **Add Environment Variables**:

   ```env
   FLASK_ENV=production
   SECRET_KEY=<generate-random-key>
   JWT_SECRET_KEY=<generate-random-key>
   DATABASE_URL=<your-postgresql-url>
   MAIL_USERNAME=your-email@gmail.com
   MAIL_PASSWORD=<gmail-app-password>
   FRONTEND_URL=https://your-app.vercel.app
   ```

5. Click **Create Web Service**

#### 3. Initialize Database

After deployment, run database initialization:

1. Go to your web service dashboard
2. Click **Shell** (top right)
3. Run:
   ```bash
   python -c "from app.models import create_all_tables; create_all_tables()"
   python seed/seed.py  # Optional: Add sample data
   ```

---

### Gmail Setup

To send verification emails:

1. **Enable 2-Factor Authentication**
   - Go to [Google Account Security](https://myaccount.google.com/security)
   - Enable 2-Step Verification

2. **Generate App Password**
   - Go to [App Passwords](https://myaccount.google.com/apppasswords)
   - Select **Mail** and **Other (Custom name)**
   - Name it "Rotation Ready"
   - Click **Generate**
   - Copy the 16-character password
   - Use this as `MAIL_PASSWORD`

3. **Verify Configuration**
   - Test by registering a new user
   - Check if verification email arrives

---

### Verify Backend Deployment

```bash
# Check health
curl https://your-app.onrender.com/

# Test API endpoint
curl https://your-app.onrender.com/api/v1/rotation-city/
```

Expected: JSON response with rotation cities

---

## Part 2: Frontend Deployment (Vercel)

### 1. Prepare Frontend

Update API base URL:

```javascript
// frontend/src/config/constants.js
export const API_BASE_URL = import.meta.env.VITE_API_URL || 'https://your-app.onrender.com/api/v1';
```

### 2. Deploy to Vercel

#### Option A: Vercel CLI

```bash
cd frontend

# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

#### Option B: Vercel Dashboard

1. **Go to Vercel Dashboard**
   - Visit [vercel.com](https://vercel.com)
   - Sign up or log in with GitHub

2. **Import Repository**
   - Click **Add New** → **Project**
   - Import your GitHub repository
   - Select the repository

3. **Configure Project**
   
   | Setting | Value |
   |---------|-------|
   | **Framework Preset** | Vite |
   | **Root Directory** | `frontend` |
   | **Build Command** | `npm run build` |
   | **Output Directory** | `dist` |
   | **Install Command** | `npm install` |

4. **Add Environment Variables**
   
   ```env
   VITE_API_URL=https://your-app.onrender.com/api/v1
   ```

5. **Deploy**
   - Click **Deploy**
   - Wait 2-3 minutes
   - Your app will be live at `https://your-app.vercel.app`

### 3. Update Backend CORS

Update `FRONTEND_URL` in Render environment variables:

```env
FRONTEND_URL=https://your-app.vercel.app
```

Redeploy backend for changes to take effect.

---

## Part 3: Custom Domain (Optional)

### Backend (Render)

1. Go to web service settings
2. Click **Custom Domain**
3. Add your domain (e.g., `api.yourdomain.com`)
4. Update DNS records with provided values

### Frontend (Vercel)

1. Go to project settings
2. Click **Domains**
3. Add your domain (e.g., `yourdomain.com`)
4. Update DNS records with provided values

---

## Environment Variables Reference

### Backend (Render)

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `FLASK_ENV` | Yes | Environment | `production` |
| `SECRET_KEY` | Yes | Flask secret key | Random 32-char hex |
| `JWT_SECRET_KEY` | Yes | JWT signing key | Random 32-char hex |
| `DATABASE_URL` | Yes | PostgreSQL connection | Auto-filled by Render |
| `MAIL_USERNAME` | Yes | Gmail address | `your-email@gmail.com` |
| `MAIL_PASSWORD` | Yes | Gmail App Password | 16-char password |
| `FRONTEND_URL` | Yes | Frontend URL for CORS | `https://app.vercel.app` |
| `MAIL_SERVER` | No | SMTP server | `smtp.gmail.com` (default) |
| `MAIL_PORT` | No | SMTP port | `587` (default) |

### Frontend (Vercel)

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `VITE_API_URL` | Yes | Backend API URL | `https://api.onrender.com/api/v1` |

---

## Monitoring & Logs

### Render

- **View Logs**: Dashboard → Service → Logs tab
- **Metrics**: Dashboard → Service → Metrics tab
- **Shell Access**: Dashboard → Service → Shell button

### Vercel

- **View Logs**: Project → Deployments → Click deployment → Functions tab
- **Analytics**: Project → Analytics tab (paid plans)

---

## Database Backups

### Render PostgreSQL

1. Dashboard → Database → Backups tab
2. Click **Create Backup**
3. Download `.sql` file

### Restore Backup

```bash
# From local machine
psql <DATABASE_URL> < backup.sql
```

---

## Troubleshooting

### Issue: "Application Error" on Render

**Solution**:
1. Check logs: Dashboard → Service → Logs
2. Verify environment variables are set
3. Ensure `Procfile` or start command is correct
4. Check Python version matches `runtime.txt`

### Issue: CORS Errors

**Solution**:
1. Verify `FRONTEND_URL` in backend env variables
2. Ensure URL matches exactly (no trailing slash)
3. Check backend CORS configuration in `app/__init__.py`

### Issue: Database Connection Failed

**Solution**:
1. Verify `DATABASE_URL` is set correctly
2. Check database is running (Render dashboard)
3. Ensure web service and database are in same region
4. Use **Internal Database URL** (not external)

### Issue: Emails Not Sending

**Solution**:
1. Verify Gmail App Password is correct
2. Check 2FA is enabled on Gmail
3. Check logs for email errors
4. Test SMTP connection:
   ```python
   import smtplib
   server = smtplib.SMTP('smtp.gmail.com', 587)
   server.starttls()
   server.login('your-email@gmail.com', 'app-password')
   server.quit()
   ```

### Issue: Build Fails on Vercel

**Solution**:
1. Check build logs in Vercel dashboard
2. Verify `package.json` scripts are correct
3. Ensure all dependencies are in `package.json`
4. Try building locally: `npm run build`

### Issue: API Requests Fail from Frontend

**Solution**:
1. Check `VITE_API_URL` is set correctly
2. Verify backend is running
3. Check browser console for errors
4. Test API directly: `curl https://api-url/endpoint`

---

## Production Best Practices

### Security

1. **Environment Variables**: Never commit secrets to Git
2. **HTTPS**: Ensure all traffic uses HTTPS
3. **CORS**: Restrict to your frontend domain only
4. **Rate Limiting**: Configure appropriate rate limits
5. **SQL Injection**: Use parameterized queries (SQLAlchemy handles this)

### Performance

1. **Database Indexes**: Add indexes on frequently queried columns
2. **Caching**: Implement Redis for caching (future enhancement)
3. **CDN**: Use Vercel's built-in CDN for frontend assets
4. **Image Optimization**: Compress images before upload
5. **Database Connection Pooling**: Configure in SQLAlchemy

### Monitoring

1. **Error Tracking**: Consider adding Sentry
2. **Uptime Monitoring**: Use UptimeRobot or similar
3. **Log Aggregation**: Use Render's logging or external service
4. **Performance Monitoring**: Monitor API response times

---

## Scaling

### Backend (Render)

- Upgrade to **Starter** plan for:
  - Better performance
  - More resources
  - No cold starts

- Scale horizontally:
  - Increase worker count in start command
  - Add more web service instances

### Database

- Upgrade PostgreSQL plan for:
  - More storage
  - Better performance
  - Automated backups

### Frontend (Vercel)

- Vercel scales automatically
- No configuration needed
- Supports millions of requests

---

## Rollback

### Render

1. Dashboard → Service → Deployments
2. Click **Rollback** on previous deployment

### Vercel

1. Project → Deployments
2. Click ⋯ on previous deployment → **Promote to Production**

---

## Cost Estimate

### Free Tier (Development)

- **Render**: Free PostgreSQL (limited storage)
- **Render Web Service**: Free (with cold starts)
- **Vercel**: Free (with limits)
- **Total**: $0/month

### Paid Tier (Production)

- **Render Starter**: $7/month (web service)
- **Render PostgreSQL**: $7/month (basic)
- **Vercel Pro**: $20/month (optional, for analytics)
- **Total**: $14-34/month

---

## Next Steps After Deployment

1. ✅ Set up custom domain
2. ✅ Configure monitoring alerts
3. ✅ Set up automated backups
4. ✅ Add error tracking (Sentry)
5. ✅ Configure CI/CD pipeline
6. ✅ Load test the application
7. ✅ Document API with Swagger

---

**Questions?** Check [DEPLOYMENT.md](../DEPLOYMENT.md) or open an issue.
