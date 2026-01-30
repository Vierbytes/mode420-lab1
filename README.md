# Lab 1: Full-Stack Integration Analysis

## Reflection Document

---

### Question 1: CORS Explained

When I first started working with MERN applications that have separate client and server repositories, I kept running into these frustrating CORS (Cross-Origin Resource Sharing) errors. After some research, I finally understand what's happening here.

CORS errors occur because browsers have a security feature that blocks requests made from one origin (like `http://localhost:3000` where my React app runs) to a different origin (like `http://localhost:5000` where my Express server runs). Even though both are on localhost, the different port numbers make them "different origins" in the browser's eyes. The browser sends a preflight request to check if the server allows the cross-origin request, and if the server doesn't respond with the right headers, we get that dreaded CORS error.

Two strategies I learned for resolving CORS during local development:

1. **Using a Proxy in React**: I can add a `"proxy": "http://localhost:5000"` line to my React app's `package.json`. This tells the development server to forward API requests to my backend, so from the browser's perspective, the requests stay on the same origin. This was actually the easiest fix I found.

2. **Installing the CORS Middleware**: On the server side, I can install the `cors` npm package and use it as middleware in Express with `app.use(cors())`. This configures the server to send the proper headers that tell the browser "yes, I allow requests from this other origin."

---

### Question 2: Environment Management

I made the mistake of hardcoding API URLs directly into my React components early on, and it caused real problems. The issue is that `http://localhost:5000` works fine on my machine during development, but when I deploy to production, that URL is completely wrong; my server will be at a totally different address like `https://myapp-api.herokuapp.com`.

Using `.env` files solves this elegantly. On the React side, I create a `.env` file with variables that start with `REACT_APP_`, like `REACT_APP_API_URL=http://localhost:5000`. Then in my code, I use `process.env.REACT_APP_API_URL` instead of the hardcoded string. When I deploy, I just set that environment variable to the production URL, and my code automatically uses the right one without any changes.

On the server side, I use the `dotenv` package. I create a `.env` file with things like `PORT=5000` and `MONGODB_URI=mongodb://localhost/mydb`, then call `require('dotenv').config()` at the top of my server file. This keeps sensitive information like database credentials out of my code and lets me configure different values for different environments.

---

### Question 3: Data Fetching Trade-offs

After working with both `fetch` and `axios`, I found that `axios` has a key advantage for complex applications: **automatic JSON transformation**.

With the native `fetch` API, I always have to remember to call `.json()` on the response to parse it, and I need to manually stringify data when sending POST requests. With `axios`, request and response data is automatically transformed to and from JSON. This seems like a small thing, but in a complex app with dozens of API calls, it reduces boilerplate code significantly and eliminates a whole category of bugs where I might forget to parse or stringify something. Axios also has better error handling out of the box; it automatically rejects promises for HTTP error status codes, while `fetch` considers any completed request a success even if it returned a 404 or 500.
