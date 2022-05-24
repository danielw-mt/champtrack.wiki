# Account info

Google Account with Janina's phonenumber: [madlabhandball@gmail.com](mailto:madlabhandball@gmail.com)\
The Google Account is used for Firebase Database. We use Firestore service from Firebase as this shall provide also local storage. Find the project in the Firebase Dashboard: <https://console.firebase.google.com/u/1/>.

# Set up

Adressing issue #36

## Set Up Cloud Firestore DB (only once for entire project)

followed <https://firebase.google.com/docs/firestore/quickstart?authuser=1>:\
The project is called _Handball Performance Tracker_. We used "Testmodus" as Security mode and europe-central as storage place for the Firestore Database.

## Add Firestore project to our flutter project (only once for entire project)

followed <https://firebase.google.com/docs/flutter/setup?authuser=1&platform=ios>:\
Used Commands:

`curl -sL https://firebase.tools | bash`\
`firebase login` (with group gmail account)\
`dart pub global activate flutterfire_cli`\
`flutterfire configure --project=handball-performance-tracker`

## Use Firebase in the Flutter project (individually after cloning the project)

To use firebase in our Flutter project you need to install the plugin with `flutter pub add cloud_firestore` or just push `pub get` in your IDE.

# Database layout

Adressing issue #38

## Firestore: General information

- data stored in documents, that are organized in collections
- **documents**:
  - contain a set of key ("field")-value pairs
  - lightweight, json-like records
  - contain strings/lists/maps
  - max 1 MB
  - can contain subcollections
- **collections**:
  - containers for documents
  - can only contain documents
  - no need to "create" or "delete" collections
  - after creating the first document in a collection, it exists
  - after deleting all of the documents in a collection, it no longer exists
- references:
  - can be retrieved for every document/collection
  - can be created no matter if the document exists, does not perform any network operations
- indexing
  - indexes are used to quickly look up the locations of queried items in the database
  - used for all queries in firestore
  - single-field indexes:
    - store a sorted mapping of all the documents in a collection that contain a specific field
    - automatically maintained by firestore forr each field in a document and each subfield in a map
  - composite indexes:
    - store sorted mapping of all documents in a collection
    - used to support queries that are not already supported by single-field-indexes
    - can be created manually during app programming
- optimized for storing large collections of small documents
- best practices:
  - avoid nesting data: when data at a location in your database is fetched,all child nodes are also retrieved automatically; _normalize_ data instead, e.g. separate information as much as possible
  - for two-way relationships, storing data redundant is the most elegant way
  - pay attention that if a value is stored redundant, it needs to be deleted from multiple locations to finally delete it

## Preliminary draft

```plaintext
// Collection
"game_data": {
	//Document
        "game_id": {
            // Collection
            "actions": {
                // Document
                "action_id": {
                    "club_id":id,
                    "game_id":id,
                    "player_id":id,
                    "type":attack/defense,
                    "action_type":id,
                    "throw_location":coordinates/sector,
                    "timestamp":unix time,
                    "relative_time": seconds since game start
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
	"player_a"{
		"name":xxx,
		"club": club_id
		"games": [game_id_1, game_id_2, ...]
		"positions": [position_a, ...]
	}
	...
}

// Collection
"clubs"{
	// Document
	"club_id"{
		"name": xxx,
		"players": [player_id_a, player_id_b, ...]
	}
	...
}

// Collection
"games"{
	// Document
	"game_id"{
		"date": date,
		"club": club_id,
		"start_time": unix timestamp,
		"stop_time": unix timestamp,
		"score_home":number,
		"score_guest":number,
		"players": [player_id_a, player_id_b, ...]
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