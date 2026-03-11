# Update system
sudo apt update

# Install Apache
sudo apt install apache2 -y

# Start Apache
sudo systemctl start apache2

# Enable Apache
sudo systemctl enable apache2


# Edit index page on Server 1
sudo nano /var/www/html/index.html

Server 1


# Edit index page on Server 2
sudo nano /var/www/html/index.html

Server 2


# Restart Apache
sudo systemctl restart apache2


# Check Apache status
sudo systemctl status apache2


# Test web server locally
curl localhostcd L