## REST API

### Login
```
POST /login

Body {
  username: string;
}

Response {
  userId: number;
}
```

### Battle
```
GET /battle/:id

Body {
  userId: number;
}

Response {
  id: number;
}
```

```
POST /battle 
// creating new battle

Body {
  userId: number;
}

Response {
  id: number;
}
```

### Ship
```
POST /ship
add new ship on map

Body {
  coords: number[][]; // @example [[1,2],[1,3],[1,4],[1,5]]
}

Response {
  id: number; // ship id
  coords: number[][];
}
```

```
PUT /ship/:id
change ship location on map

Body {
  coords: number[][]; // @example [[1,2],[1,3],[1,4],[1,5]]
}

Response {
  id: number; // ship id
  coords: number[][];
}
```

```
DELETE /ship/:id
delete ship from map

Response {
  id: number; // ship id
}
```

## WebSocket

### Client messages
```
/joined

Body {
  userId: number;
}
```

```
/ready

Body {
  userId: number;
}
```

```
/attack

Body {
  userId: number;
  coords: [number, number]; @example [0,3]
}
```

### Server messages
```
/joined

Body {
  userId: number;
}
```

```
/finish

Body {
  isWinner: boolean;
}
```

```
/attack-result

Body {
  coords: [number, number];
  status: 'empty' | 'hurt' | 'destroyed';
}
```

```
/turn

Body {
  userId: number;
}
```