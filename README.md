
# Crypto Pipeline

An interactive educational web application for exploring
cryptography, cryptanalysis and web authentication.

Developed as part of my Cybersecurity studies at
Lviv Polytechnic National University.

[Live Demo](https://crypto-pipeline-eight.vercel.app/)

## Technologies

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel)

## Features

### Classical Cryptography

- Caesar cipher encryption and decryption
- Ukrainian and English alphabet support
- Columnar transposition cipher
- Interactive permutation matrix visualization
- Data transfer between cryptographic modules
- TXT report export

### Cryptanalysis

- Text statistics
- Character frequency analysis
- Caesar cipher brute-force demonstration
- Visual representation of character distribution

### Simplified DES (S-DES)

- 10-bit key and 8-bit ciphertext block
- Round key generation
- Permutations, XOR operations and S-boxes
- Step-by-step decryption log

### Diffie-Hellman & MITM

- Interactive Diffie-Hellman key exchange
- Modular exponentiation using JavaScript BigInt
- Public and shared key calculations
- Man-in-the-middle attack simulation
- Visualization of unauthenticated key exchange risks

### Authentication

- Client-server authentication using Express
- SHA-256 hashing demonstration
- JSON Web Token generation and verification
- Bearer token authentication
- Token expiration
- Protected API endpoint

## Project Structure

    crypto-pipeline/
    ├── app.js
    ├── index.html
    ├── style.css
    ├── server.js
    ├── package.json
    ├── package-lock.json
    └── vercel.json

## Run Locally

Install dependencies:

    npm install

Start the server:

    node server.js

Open http://localhost:3000 in your browser.

## Learning Outcomes

Through this project, I explored:

- Classical and symmetric cryptography
- Cryptanalysis techniques
- Key exchange protocols
- Authentication and access control
- REST API development
- Client-server communication
- Web application deployment

## Security Notice

This project was created for educational purposes.
The cryptographic implementations and authentication
mechanisms are demonstrations, not production-ready
security solutions.

The authentication module requires further improvements,
including secure secret management, password hashing
with salt and stronger input validation.

Do not use real credentials or sensitive information.

## Author

Maria Pazderska

Cybersecurity student at Lviv Polytechnic
National University.
