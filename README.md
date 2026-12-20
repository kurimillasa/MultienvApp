# MultiEnv Ticket Management System

A full-stack application using Flask for both frontend and backend services, demonstrating environment-specific ticket management.

## Project Structure

```
multienv/
├── docker-compose.yml
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── .env
│   └── prod/
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       └── .env
└── frontend/
    ├── app.py
    ├── requirements.txt
    ├── Dockerfile
    └── .env
```

## Environment Configuration

### Backend Development Environment (.env)
```
PORT=3001
MONGO_URI=your_dev_mongodb_uri
```

### Backend Production Environment (.env)
```
PORT=3002
MONGO_URI=your_prod_mongodb_uri
```



### Requirements
```
flask==2.0.1
flask-cors==3.0.10
python-dotenv==0.19.0
pymongo==3.12.0
requests==2.26.0
```



### Using Docker Compose
```bash
docker-compose up
```

## Accessing the Application

- Frontend: http://localhost:3000/
- Development Environment: http://localhost:3001/dev
- Production Environment: http://localhost:3002/prod



## Security Considerations

- Never commit `.env` files to version control
- Use different MongoDB databases for dev and prod
- Implement proper authentication
- Use secure headers

## Implementation

# Working Application:
Home Page:
<img width="1410" height="472" alt="image" src="https://github.com/user-attachments/assets/09db964f-ea90-4a9e-9231-9f9ba8d18ebe" />

Prod Page:
<img width="1412" height="721" alt="image" src="https://github.com/user-attachments/assets/90e56488-be35-4b96-b11c-952347796f98" />

Dev Page:
<img width="1416" height="530" alt="image" src="https://github.com/user-attachments/assets/ce76fff7-ca97-49b9-97fc-e39f98126152" />

Mongo DB:
<img width="1512" height="780" alt="image" src="https://github.com/user-attachments/assets/8ce7012c-f551-49c7-91f2-19edb61b2c60" />
<img width="1173" height="782" alt="image" src="https://github.com/user-attachments/assets/353874e9-ca2d-48db-97f4-f8fa0ef7b0a9" />


Status of Docker Images:
<img width="1917" height="641" alt="image" src="https://github.com/user-attachments/assets/076453b9-0980-44ee-bd6e-ee0b385930b6" />

<img width="1917" height="641" alt="image" src="https://github.com/user-attachments/assets/e986b51f-52ba-45e9-aab1-b64119cd350c" />

Execution Logs of docker-compose up:
<img width="1506" height="751" alt="image" src="https://github.com/user-attachments/assets/a8203bb3-6f59-4822-99b5-6a37be3368b2" />

<img width="1497" height="782" alt="image" src="https://github.com/user-attachments/assets/1ad5f00e-aedf-4477-b4ed-13e09da1a593" />

