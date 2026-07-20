# 🧠 Redis: Qu'est-ce que c'est ?

> Définition Simple >
> REmote Dictionary Server:  Redis est une base de données en mémoire, ultra-rapide, qui stocke des structure de données (clé-valeur, listes, table de hashage, etc).

## Partie 1: Redis Pub/Sub mode
### ⚙️ Fonctionnement Technique 

Comme Redis gère sont propre serveur de manière mono-threadé (pratique pour eviter les races condition), les services vont comuniquer  avec Redis par le biais d'un **`Canal`** Pub/Sub (Publish / Subscribe).

---

### Qu'est ce qu'un canal ? 

**⚠️ un canal est simplement un tuyau de communication de passage direct:**

* Tous les services réglée sur le meme canal entendent tout ce qui y est dit.

* Si personne n'écoute le canal pendant que le message est diffusé, le message disparait dans le vide.

* Le service qui parle (le Publisher) ne sait pas combien de service l'écoutent (les Subscriber), ni qui ils sont.

* Les services qui ont besoin de communiquer via le canal n'ont pas besoin de connaître leur ip respective, mais seulement le nom du canal.

* Le canal n'a aucune mémoire, il n'y a donc aucun historique.

#### Le fonctionnement technique sous le capot

par exemple, si un service du backend publie un message sur un canal : 

1. Redis chercher dans sa table de routage interne tous les clients actuellement connectés et abonnés à ce nom de canal.

2. Redis pousse le message directement dans le socket réseau de chaque abonné en temps réel

### Comment le mettre en place ?

#### **Sur NestJS :**

* Coté émetteur (Publisher) : 
	* Un client classique de Redis sera necessaire (comme `ioredis` ou le module de microservice de NestJS)

exemple : si un joueur clique sur "trouver un match",sur NestJS il faut exécuter ces commandes :

``` typescript

//exemple de construction du message
const payload = JSON.stringify({ userId: "42", elo: 1250});

// on publie le message sur le canal "matchmaking:events"
await redisClient.publis("matchmaking:events", payload);
```

* Coté recepteur (Subscriber) :
	* ⚠️ Avec NestJS quand une connexion Redis passe en mode `SUBSCRIBE`, la connexion reste bloquée en mode lecture sur le canal et ne peut plus exécuter de commande classique comme (`GET`, `SET` ou `HSET`) Il faut donc prévoir **deux connexions Redis distinctes** : une pour les requetes et une autre pour recevoir les message en tant que subscriber
<br>
*(n'hésitez pas a chercher vos propre exemple, je suis pas sûr de la syntaxe et de la pertinence par rapport a vos fonctionnalités)*

exemple : on veut recevoir la notification de fin de partie :

``` typescript

import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import Redis from 'ioredis';

@Injectable()
export class RedisSubscriberService implements OnModuleInit, OnModuleDestroy {
  // On déclare notre client dédié à l'écoute
  private subscriberClient: Redis;

  // OnModuleInit s'exécute automatiquement au démarrage du backend NestJS
  onModuleInit() {
    // 1. Initialisation de la connexion dédiée aux abonnements
    this.subscriberClient = new Redis({
      host: 'localhost', // ou le nom du conteneur Docker redis
      port: 6379,
    });

    const channel = 'game:finished';

    // 2. Souscription au canal
    this.subscriberClient.subscribe(channel, (err, count) => {
      if (err) {
        console.error('❌ Erreur lors de la souscription Redis :', err);
        return;
      }
      console.log(`🚀 NestJS est maintenant en écoute sur ${count} canal/canaux (dont ${channel})`);
    });

    // 3. Écoute des messages entrant en temps réel
    this.subscriberClient.on('message', (receivedChannel, message) => {
      if (receivedChannel === channel) {
        console.log(`⚡ Message reçu depuis Go sur [%s] : %s`, receivedChannel, message);
        
        // On transfère le JSON à une fonction qui va faire le traitement métier
        this.handleGameFinished(message);
      }
    });
  }

  // Fonction pour traiter la donnée envoyée par ton code Go
  private handleGameFinished(payload: string) {
    try {
      // Transformation de la string JSON en objet TypeScript
      const data = JSON.parse(payload);
      
      console.log(`🏆 Victoire confirmée : Joueur ${data.winnerId} a gagné ${data.score} dans ${data.roomId} !`);
      
      // C'est ici que NestJS va par exemple :
      // 1. Mettre à jour PostgreSQL pour sauvegarder l'historique du match
      // 2. Modifier le score ELO du joueur dans la base principale
      // 3. Envoyer une notification Socket.io au frontend
      
    } catch (error) {
      console.error('❌ Erreur de lecture du JSON reçu :', error);
    }
  }

  // Nettoyage propre quand le serveur NestJS s'éteint
  onModuleDestroy() {
    this.subscriberClient.quit();
  }
}

```

#### (moins interessant pour vous) **En GO :** 

* Coté émetteur (Publisher) : 
	* En GO, pour envoyer des données proprement dans un canal Redis on utilise des `Stuct` que l'on transforme en JSON grace au package standard encoding/json (technique = Marshaling)

exemple : si on veut envoyer le score d'un match  :

``` go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"github.com/redis/go-redis/v9"
)

// 1. On définit la structure du message qu'on veut envoyer à NestJS
// Les balises `json:"..."` indiquent comment nommer les clés dans le JSON final
type GameResultEvent struct {
	RoomID   string `json:"roomId"`
	WinnerID string `json:"winnerId"`
	Score    string `json:"score"`
}

func main() {
	ctx := context.Background()

	// Initialisation du client Redis
	rdb := redis.NewClient(&redis.Options{
		Addr: "localhost:6379",
	})

	// 2. On crée l'événement suite à la fin d'une partie par exemple
	event := GameResultEvent{
		RoomID:   "room_88",
		WinnerID: "user_42",
		Score:    "5-3",
	}

	// 3. Transformation de la struct Go en format JSON (Marshal)
	payload, err := json.Marshal(event)
	if err != nil {
		log.Fatalf("❌ Erreur lors de la transformation en JSON : %v", err)
	}

	// 4. Publication sur le canal "game:finished"
	channel := "game:finished"
	err = rdb.Publish(ctx, channel, payload).Err()
	if err != nil {
		log.Fatalf("❌ Erreur de publication Redis : %v", err)
	}

	// À ce stade, le message '{"roomId":"room_88","winnerId":"user_42","score":"5-3"}'
	// est expédié instantanément dans le canal !
	fmt.Printf("📢 Événement publié avec succès sur [%s] : %s\n", channel, string(payload))
}
```

* Coté recepteur (Subscriber) :

exemple: on veut recuperer un certain event pour le matchmaking :

``` go
package main

import (
	"context"
	"fmt"
	"github.com/redis/go-redis/v9"
)

var ctx = context.Background()

func main() {
	// 1. Initialisation de la connexion Redis
	rdb := redis.NewClient(&redis.Options{
		Addr: "localhost:6379", // L'adresse du conteneur Redis via Docker
	})

	// 2. Souscription au canal (Subscribe)
	pubsub := rdb.Subscribe(ctx, "matchmaking:events")
	
	// Bonne pratique : on s'assure de fermer la souscription quand le programme s'arrête
	defer pubsub.Close()

	// 3. Récupération du canal Go (Go Channel)
	// go-redis transforme le flux réseau Redis en un canel natif Go !
	ch := pubsub.Channel()

	fmt.Println("🚀 Service Go en écoute sur 'matchmaking:events'...")

	// 4. Boucle infinie d'écoute
	// Chaque fois que NestJS fait un PUBLISH, cette boucle se réveille instantanément
	for msg := range ch {
		fmt.Printf("⚡ Event reçu sur [%s] : %s\n", msg.Channel, msg.Payload)
		
		// C'est ici que tu appelles ta fonction pour traiter le joueur
		// Ex: go processMatchmaking(msg.Payload)
	}
}
```

### Que faire avec les message recu ?

* Le message reçu par le subscriber ne représente qu'un string sous format JSON.
* Si le message avait pour but de communiquer une notification passagère alors on peut le parser manuelement.
* En revenche si le message communique des données ou structure de donné a stocker sur la DB pour que tous les service y ait accès alors il faudrait communiquer avec Redis directement pour lui dire quel type de structure et quelle donnée inscrire ou modifier dans cette même structure.
* Redis prend en compte plusieur types de structures, qui ont toutes des fonctionnalités et des possibilités d'accès/modification differentes suivant le cas d'utilisation.

#### Voici les types de structure interessants de Redis :

| structure  | commande clés            | utilisation                                                                                           | dans le projet ?                |
| ---------- | ------------------------ | ----------------------------------------------------------------------------------------------------- | ------------------------------- |
| Hash       | `HSET` ,`HGET`           | permet de stocker un objet avec plusieurs champs <br>et de modifier un seul champ sans tout réécrire. | Salle de jeu (Room/ Lobbies)    |
| Sorted Set | `ZSET`, `ZADD`, `ZRANGE` | Trie automatiquement par le elo ou autre.                                                             | Matchmaking par elo             |
| List       | `LPUSH`, `RPOP`          | list First In First Out                                                                               | file d'attente simple / tournoi |
| Set        | `SADD`, `SREM`           | une liste sans doublon, pratique pour savoir qui<br>est en partie ou connecté a un lobby ou en partie | statut en ligne des joueurs     |

###  comment une interation complète se déroule : 

Le joueur clique sur "Trouver une partie" sur le web :

1. NestJS reçoit la requête HTTP/WebSocket.

	* NestJS prend le micro (Canal Pub/Sub) et crie : PUBLISH channel:matchmaking '{"action":"join", "user":"42", "elo":1200}'.

2. Ton service Go entend le message :

	* Go écoutait le canal channel:matchmaking. Il reçoit le JSON et comprend que le joueur 42 veut jouer.

3. Go utilise une Structure de Données :

	* Go va écrire dans la mémoire de Redis (dans un ZSET) : ZADD queue:elo 1200 "42".

	* Go vérifie s'il y a un adversaire proche. Il trouve le joueur "88" (ELO 1210).

4. Go crée la salle et nettoie la file :

	* Go supprime les deux joueurs de la file : ZREM queue:elo "42" "88".

	* Go stocke la nouvelle salle dans un Hash : HSET room:1 "p1" "42" "p2" "88" "status" "starting".

    Go prévient tout le monde :

	* Go prend le micro et crie sur un autre canal : PUBLISH channel:games '{"event":"match_found", "room":"1", "players":["42", "88"]}'.

	* NestJS entend ça et redirige les écrans de tes deux joueurs vers la partie !

--- 

## Partie 2: Redis Streams
### ⚙️ Fonctionnement Technique 

le mode Pub/Sub ressemble à de la **radio en direct** (si tu n'es pas là pour l'écouter, le son est perdu à jamais), **Redis Streams** ressemble plutot à un service de **streaming vidéo** (le contenu est enregistré sur un serveur, on peux le regarder quand on veux, le mettre en pause, et reprendre là où on étais arrêté).

Sous le capot, un Stream Redis est un **journal d'événements persistant (Append-Only Log)**, très proche de technologies industrielles comme Apache Kafka.

---

### Qu'est-ce qu'un Stream ? 

**⚠️ Un Stream est un espace de stockage permanent et ordonné :**

* **Persistance totale :**
	* Contrairement au canal Pub/Sub, Redis Streams écrit et conserve les messages en mémoire (et sur disque selon la configuration). Si le service Go ou NestJS redémarre, aucun message n'est perdu.

* **Accusé de réception (ACK) :** 
	* Le récepteur doit explicitement envoyer un signal `XACK` à Redis pour dire : *"C'est bon, j'ai fini de traiter le message, tu peux le marquer comme validé"*.

* **PEL (Pending Entries List) :** 
	* Si un service récupère un message mais crash *avant* d'avoir envoyé son ACK, Redis conserve ce message dans une liste d'attente spécifique. Au redémarrage, le service peut demander à récupérer ses tâches non finalisées pour éviter toute perte.

* **Consumer Groups (Groupes de Consommateurs) :** 
	* Permet de répartir la charge de lecture. Si le backend NestJS est dupliqué sur 3 conteneurs Docker pour gérer la charge, Redis distribuera intelligemment les messages du Stream pour qu'un même score de match ne soit traité **qu'une seule fois**, évitant ainsi les corruptions de données et les *race conditions*.

---

### Le fonctionnement technique sous le capot

Pour enregistrer de manière sécurisée un événement (comme le score final d'un match ou la progression d'un tournoi ) :

1. Un service (ex: le moteur de jeu en Go) écrit un événement dans le Stream avec un ID unique généré automatiquement par Redis (basé sur le timestamp, ex: `1689504000000-0`).
2. Le message reste stocké dans le Stream.
3. Le service consommateur (ex: NestJS) demande à lire les nouveaux messages via son **Consumer Group**.
4. Une fois le traitement en base de données PostgreSQL terminé, NestJS renvoie l'ID du message à Redis avec la commande `XACK`.

---

### Comment le mettre en place ?

#### **Sur NestJS (Côté émetteur / Producteur) :**

Lorsque l'utilisateur effectue une action critique sur le web (ex: lancer un tournoi ou rejoindre une file classée), NestJS inscrit l'événement dans le Stream avec la commande `XADD`. Contrairement au Pub/Sub, cette donnée est persistée dans Redis.

*Exemple : Envoi d'une demande de création de tournoi vers le service Go*

```typescript
import { Injectable } from '@nestjs/common';
import Redis from 'ioredis';

@Injectable()
export class TournamentPublisherService {
  private redisClient: Redis;

  constructor() {
    this.redisClient = new Redis({
      host: 'localhost', // ou le nom du service Docker
      port: 6379,
    });
  }

  async publishTournamentCreation(tournamentId: string, players: string[]) {
    const streamName = 'tournament:commands';

    try {
      // 1. Préparation du payload sous forme de paires clé-valeur
      // XADD prend un format plat : [clé, valeur, clé, valeur...]
      const messageId = await this.redisClient.xadd(
        streamName,
        '*', // '*' demande à Redis de générer un ID temporel unique (ex: 1689504000000-0)
        'action', 'create_bracket',
        'tournamentId', tournamentId,
        'players', JSON.stringify(players),
        'timestamp', Date.now().toString()
      );

      console.log(`📦 [Stream] Commande de tournoi envoyée avec succès (ID: ${messageId})`);
      return messageId;
    } catch (error) {
      console.error('❌ Erreur lors de la publication dans le Stream :', error);
      throw error;
    }
  }
}

```



#### Sur NestJS (Côté récepteur / Consommateur) :

Côté NestJS, il faut créer un service qui écoute le Stream en tâche de fond. Pour garantir qu'aucun message ne soit perdu lors d'un crash de NestJS, il faut utiliser un Consumer Group avec accusé de réception (XACK).  

*Exemple : Consommer le score et le sauvegarder de manière sécurisée en base de données

``` typescript

import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import Redis from 'ioredis';

@Injectable()
export class RedisStreamConsumerService implements OnModuleInit, OnModuleDestroy {
  private redisClient: Redis;
  private isRunning = true;

  async onModuleInit() {
    // 1. Initialisation de la connexion Redis
    this.redisClient = new Redis({
      host: 'localhost',
      port: 6379,
    });

    const streamName = 'game:results';
    const groupName = 'nestjs_group';

    // 2. Création du Consumer Group si non existant
    // 'MKSTREAM' crée automatiquement le Stream s'il n'existe pas encore
    try {
      await this.redisClient.xgroup('CREATE', streamName, groupName, '$', 'MKSTREAM');
      console.log(`📦 Consumer Group [${groupName}] configuré !`);
    } catch (err: any) {
      // Si le groupe existe déjà, Redis lève une erreur "BUSYGROUP", qu'on ignore proprement
      if (!err.message.includes('BUSYGROUP')) {
        console.error('❌ Erreur lors de la création du Consumer Group :', err);
      }
    }

    // 3. Lancement de la boucle asynchrone de lecture (non-bloquante pour NestJS)
    this.consumeStream(streamName, groupName);
  }

  private async consumeStream(stream: string, group: string) {
    const consumerName = 'nestjs_backend_instance_1';

    console.log(`📡 NestJS commence à écouter le Stream [${stream}]...`);

    while (this.isRunning) {
      try {
        // XREADGROUP lit les nouveaux messages
        // 'COUNT', '1' : On traite les messages un par un pour éviter de surcharger
        // 'BLOCK', '2000' : S'il n'y a pas de message, on attend poliment 2 secondes avant de reboucler
        // '>' : Demande uniquement les nouveaux messages jamais délivrés à d'autres consommateurs
        const response = await this.redisClient.xreadgroup(
          'GROUP', group, consumerName,
          'COUNT', '1',
          'BLOCK', '2000',
          'STREAMS', stream, '>'
        );

        if (!response) continue; // Aucun message durant l'attente, on recommence

        const [streamKey, messages] = response[0];
        for (const msg of messages) {
          const [messageId, fields] = msg;
          
          // Conversion du format plat [key, value, key, value] de Redis en objet JS propre
          const data: Record<string, string> = {};
          for (let i = 0; i < fields.length; i += 2) {
            data[fields[i]] = fields[i + 1];
          }

          console.log(`⚡ [Stream] Nouveau message détecté (ID: ${messageId}) :`, data);

          // 4. Traitement métier (Sauvegarde dans PostgreSQL)
          const dbSaved = await this.saveMatchResultToPostgres(data);

          if (dbSaved) {
            // 5. Envoi de l'accusé de réception (ACK) pour effacer le message de la file d'attente active
            await this.redisClient.xack(stream, group, messageId);
            console.log(`✅ Message ${messageId} validé avec succès (ACK) !`);
          } else {
            console.warn(`⚠️ Échec de traitement pour le message ${messageId}. Il sera conservé pour une tentative ultérieure.`);
          }
        }
      } catch (error) {
        console.error('❌ Erreur lors de la consommation du Stream :', error);
        // Attente de sécurité avant de retenter pour éviter de boucler à l'infini en cas de panne de Redis
        await new Promise((resolve) => setTimeout(resolve, 5000));
      }
    }
  }

  // Simulation d'écriture sécurisée dans votre BDD PostgreSQL 
  private async saveMatchResultToPostgres(data: any): Promise<boolean> {
    try {
      console.log(`💾 [Postgres] Enregistrement du match de la room ${data.roomId}...`);
      // Votre logique ORM (TypeORM/Sequelize) va ici...
      // Ex: await this.matchHistoryRepository.save(data);
      return true; // Succès
    } catch (err) {
      console.error('❌ Erreur de base de données PostgreSQL :', err);
      return false; // Échec, le message reste dans le Stream Redis
    }
  }

  onModuleDestroy() {
    this.isRunning = false;
    this.redisClient.quit();
  }
}
```


#### **En GO (Côté émetteur / Producteur) :**

C'est le service Go qui va valider la fin d'un match et l'écrire de manière robuste dans le Stream Redis pour que NestJS puisse le sauvegarder.

*Exemple : Envoi persistant du score final d'une partie*

```go
package main

import (
	"context"
	"fmt"
	"log"
	"[github.com/redis/go-redis/v9](https://github.com/redis/go-redis/v9)"
)

func main() {
	ctx := context.Background()

	// 1. Connexion au client Redis (interne au Docker, pas besoin d'encryption)
	rdb := redis.NewClient(&redis.Options{
		Addr: "localhost:6379",
	})

	// 2. Préparation des données du match sous forme de Map
	// (Le pilote go-redis nécessite une map plate de type string -> interface{})
	matchData := map[string]interface{}{
		"roomId":   "room_1042",
		"winnerId": "user_42",
		"loserId":  "user_99",
		"score":    "10-8",
	}

	// 3. Écriture dans le Stream "game:results"
	// Le caractère "*" demande à Redis de générer automatiquement l'ID temporel du message
	err := rdb.XAdd(ctx, &redis.XAddArgs{
		Stream: "game:results",
		ID:     "*",
		Values: matchData,
	}).Err()

	if err != nil {
		log.Fatalf("❌ Erreur d'écriture dans le Stream : %v", err)
	}

	fmt.Println("🚀 Score envoyé avec succès et sauvegardé dans le Stream 'game:results' !")
}
```
 

(pas fini )