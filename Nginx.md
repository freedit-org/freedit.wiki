``` 
server {
	listen xxx.xxx.xxx.xxx:80;

	server_name somadomain.com;

	access_log /var/log/nginx/freedit.access.log;

	location / {
		proxy_pass http://127.0.0.1:3001;

		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;

		# Uncomment if running via HTTP:
		# proxy_cookie_flags ~ nosecure;
	}
}
```