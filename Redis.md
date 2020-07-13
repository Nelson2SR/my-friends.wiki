# Store user session on Redis

// key to store user session
type: hash
key: mf:session:login:{token}
value: {user}

// key to store recent login
type: zset
key: mf:session:recent:{token}
value: {timestamp}

// key to store users' created group
type: list
key: mf:group:own:{token}:{groupId}
value: [{group}]

// key to store users' joined group
type: list
key: mf:group:other:{token}:{groupId}
value: [{group}]
