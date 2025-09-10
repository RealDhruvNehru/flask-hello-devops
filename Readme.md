# Flask Hello DevOps 🚀

A simple Flask app running inside Docker, returning **Hello DevOps!**

## Run locally
```bash
docker build -t flask-hello-devops .
docker run -d -p 5000:5000 flask-hello-devops
