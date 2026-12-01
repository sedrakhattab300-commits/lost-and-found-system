# Use the official Nginx image
FROM nginx:alpine

# Copy Nginx configuration
COPY nginx/default.conf /etc/nginx/conf.d/default.conf

# Copy frontend HTML files
COPY *.html /usr/share/nginx/html/

# Expose port 80
EXPOSE 80