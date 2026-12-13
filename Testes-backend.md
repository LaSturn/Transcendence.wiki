# **1. HTTPS et sécurité du transport**

Depuis n'importe quel dossier.

```
curl -k -I https://localhost:8443
```

```
curl -I http://localhost:8443
```

```
curl -I http://localhost:80
```

# **2. Validation backend — Register**

### **Mot de passe trop court**

```
curl -ki -X POST https://localhost:8443/api/auth/register \
    -H 'Content-Type: application/json' \
    -d '{"username":"TestValidation","email":"test@example.com","password":"Ab1!"}'
```

### **Email invalide**

```
curl -ki -X POST https://localhost:8443/api/auth/register \
    -H 'Content-Type: application/json' \
    -d '{"username":"TestValidation","email":"invalid","password":"Test1234!"}'
```

### **Champs manquants**

```
curl -ki -X POST https://localhost:8443/api/auth/register \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### **Username invalide**

```
curl -ki -X POST https://localhost:8443/api/auth/register \
    -H 'Content-Type: application/json' \
    -d '{"username":"@!","email":"test@example.com","password":"Test1234!"}'
```

### **Inscription valide**

```
curl -ki -X POST https://localhost:8443/api/auth/register \
    -H 'Content-Type: application/json' \
    -d '{"username":"Validation42","email":"validation42@example.com","password":"Test1234!"}'
```

**DevTools → Console**, utilise `fetch()` à la place de `curl`.

```
fetch("/api/auth/register", {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        username: "TestValidation",
        email: "test@example.com",
        password: "Ab1!"
    })
})
.then(async response => {
    console.log("HTTP Status:", response.status);
    console.log("Response:", await response.json());
});
```

**Résultat attendu :**

# **3. Authentification — Accès sans JWT**

```
curl -ki https://localhost:8443/api/friends
```

```
curl -ki https://localhost:8443/api/users/me
```

```
curl -ki https://localhost:8443/api/auth/me
```

Les deux premiers tests ont retourné `401 Unauthorized`.

```
{
    "message": "No token provided",
    "error": "Unauthorized",
    "statusCode": 401
}
```

# **4. Validation backend — Private Room**

**DevTools → Console** : room invalide

```
const ws = new WebSocket(
    "wss://localhost:8443/game/ws?mode=online&room=%40"
);

ws.onopen = () => console.log("Connected");
ws.onmessage = (e) => console.log(e.data);
ws.onerror = (e) => console.log("Error", e);
ws.onclose = (e) => console.log("Closed", e.code, e.reason);
```

# **5. Tester la validation backend Chat**

**Connexion depuis DevTools → Console**

```
const chatTest = new WebSocket(
    "wss://localhost:8443/chat/socket.io/?EIO=4&transport=websocket"
);

chatTest.onmessage = (e) => {
    console.log("Received:", e.data);

    if (e.data.startsWith("0"))
        chatTest.send("40");

    if (e.data === "2")
        chatTest.send("3");
};
```

**Testes la validation backend**

Remplace 3 = id ami connecté

**Message vide :**

```
chatTest.send('421["chat:send",{"receiverId":3,"content":""}]');
```

**Message trop long — 501 caractères :**

```
chatTest.send("422" + JSON.stringify([
    "chat:send",
    { receiverId: 3, content: "A".repeat(501) }
]));
```

**Destinataire inexistant :**

```
chatTest.send('423["chat:send",{"receiverId":999999,"content":"Test"}]');
```

**Message valide :**

```
chatTest.send('424["chat:send",{"receiverId":3,"content":"Hello"}]');
```

# **6. Simulation d'une panne backend**

### **Arrêter le Chat-service**

```
docker compose stop chat-service
```

### **Redémarrer le Chat-service**

```
docker compose start chat-service
```

### **Observer les logs**

```
docker compose logs -f --tail=50 chat-service
```