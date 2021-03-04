# Users
    1. Login
        POST /api/session
    2. Signup
        POST /api/signup
    3. Logout
        DELETE /api/session
    4. Get a User
        GET /api/users/:id

# Anime

    1. Retrieve a anime
        GET /api/anime/:id

# Vaults
    1. Retrieve all vaults
         GET /api/vaults/user/:userId
    2. Retrieve a single vault 
         GET /api/vaults/:vaultId
    3. Create a vault
        POST /api/vaults
    4. Delete a vault
        DELETE /api/vaults/:vaultId
    4. Add to a vault
        PUT /api/vaults/:vaultId
    6. Remove from vault
        DELETE /api/vaults/:vaultId/anime/:animeId
    

# Reviews

    1. Create a review
        POST /api/anime/reviews
    2. Delete a review
        DELETE /api/reviews/:reviewId
    3. Retrieve reviews for an anime
        GET GET /api/reviews/anime/:animeId

# Likes

    1. Like an anime
        POST /api/anime/like
    2. Unlike an anime
        DELETE /api/anime/like
    3. Retrieve number of likes
       GET /api/anime/likes

# Login

    1. Login existing user 
        POST /api/users/login
  

# Signup

    1. Signs up new user
        POST /api/users/signup
