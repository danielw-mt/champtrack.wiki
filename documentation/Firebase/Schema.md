
## Preliminary draft

```plaintext
// Collection
"gameData": {
	//Document
        "gameId": {
            // Collection
            "actions": {
                // Document
                "actionId": {
                    "clubId":id,
                    "gameId":id,
                    "playerId":id,
                    "type":attack/defense,
                    "actionType":id,
                    "throwLocation":coordinates/sector,
                    "timestamp":unix time,
                    "relativeTime": seconds since game start
                }  
                ...    
            }
        }
       ...
    }
}

// Collection
"players"{
	// Document
	"playerId"{
		"firstName":xxx,
                "lastName": xxx,
		"club": clubId,
                "team": teamId,
		"games": [gameId_1, gameId_2, ...]
		"positions": [position_a, ...]
	}
	...
}

// Collection
"teams"{
	// Document
	"teamId"{
                // TODO add clubID
                "clubId": xxxxxxxx,
		"name": xxx,
		"players": [playerId_a, playerId_b, ...]
	}
	...
}

// Collection
"games"{
	// Document
	"gameId"{
		"date": date,
		"club": clubId,
		"starttime": unix timestamp,
		"stoptime": unix timestamp,
		"score":number,
		"scoreOpponent":number,
		"players": [playerId_a, playeId_b, ...]
	}
	...
}
```

## Resources

- <https://firebase.google.com/docs/firestore/data-model>
- <https://firebase.google.com/docs/firestore/manage-data/add-data>
- <https://firebase.google.com/docs/firestore/query-data/queries>
- <https://firebase.google.com/docs/database/flutter/structure-data>
- <https://proandroiddev.com/working-with-firestore-building-a-simple-database-model-79a5ce2692cb>