### Public Key Infrastructure (PKI)


Name the three main components which make up PKI.

- Certificate Authority, Registration Authority and Certificate Repository.

How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.

- PKI is important for protecting data exchanged between your browser and a web server. It does this by using digital certificates that contain public keys to encrypt and decrypt data, ensuring sensitive information like passwords and credit card numbers are secure. PKI also verifies the identity of the web server to prevent fraud, ultimately creating a safe and reliable connection.

What is the main weakness of the PKI architecture?

- The main weakness of the PKI architecture is the reliance on a trusted third-party Certificate Authority (CA) to issue and manage digital certificates. If a CA's private key is compromised, it could lead to the issuance of fraudulent certificates, compromising the security of the entire PKI system. Additionally, the revocation of compromised certificates may not be immediate, leaving a window of vulnerability.