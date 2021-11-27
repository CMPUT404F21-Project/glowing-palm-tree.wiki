GET: retrieve all profiles on the server paginated\
URL: `https://glowing-palm-tree1.herokuapp.com/service/authors/`\
Example:
    
    {
        "type": "authors",      
        "data": [
            {
                "type": "author",
                "id": "https://glowing-palm-tree1.herokuapp.com/service/author/8e8a75ab-5eaa-47c9-a7d3-8f6fede1a8b1",
                "url": "https://glowing-palm-tree1.herokuapp.com/service/author/8e8a75ab-5eaa-47c9-a7d3-8f6fede1a8b1",
                "host": "https://glowing-palm-tree1.herokuapp.com/",
                "displayName": "Greg Johnson",
                "github": "http://github.com/gjohnson",
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            },
            {
                "type": "author",
                "id": "https://glowing-palm-tree1.herokuapp.com/service/author/34aa4ca7-965a-4b1a-b84d-0d7e2341ff6b",
                "url": "https://glowing-palm-tree1.herokuapp.com/service/author/34aa4ca7-965a-4b1a-b84d-0d7e2341ff6b",
                "host": "http://127.0.0.1:5454/",
                "displayName":"Lara Croft",
                "github": null,
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            }
        ]
    }


GET: retrieve their profile\
POST: update profile\
URL: `https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/`\
Example:

    {
        "type": "author",
        "data": [
            {
                "type": "author",
                "id": "https://glowing-palm-tree1.herokuapp.com/service/author/34aa4ca7-965a-4b1a-b84d-0d7e2341ff6b",
                "url": "https://glowing-palm-tree1.herokuapp.com/service/author/34aa4ca7-965a-4b1a-b84d-0d7e2341ff6b",
                "host": "https://glowing-palm-tree1.herokuapp.com/",
                "displayName": "Jingling",
                "github": null,
                "profileImage": null
            }
        ]
    }


GET: get a list of authors who are their followers\
URL: `https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/followers`\
Example:

    {
        "type": "followers",      
        "data": [
            {
                "type": "author",
                "id": "https://glowing-palm-tree1.herokuapp.com/service/author/1d698d25ff008f7538453c120f581471",
                "url": "https://glowing-palm-tree1.herokuapp.com/service/author/1d698d25ff008f7538453c120f581471",
                "host":"https://glowing-palm-tree1.herokuapp.com/",
                "displayName":"Greg Johnson",
                "github": "http://github.com/gjohnson",
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            },
            {
                "type": "author",
                "id": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                "url": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                "host": "http://127.0.0.1:5454/",
                "displayName": "Lara Croft",
                "github": "http://github.com/laracroft",
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            }
        ]
    }


DELETE: remove a follower\
PUT: Add a follower (must be authenticated)\
GET: check if follower\
URL: `https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/followers/<str:foreign_author_id>`\
Example:

    {
        "type": "follower",
        "data": [
            {
                "type": "author",
                "id": "https://glowing-palm-tree1.herokuapp.com/service/author/34aa4ca7-965a-4b1a-b84d-0d7e2341ff6b",
                "url": "https://glowing-palm-tree1.herokuapp.com/service/author/34aa4ca7-965a-4b1a-b84d-0d7e2341ff6b",
                "host": "https://glowing-palm-tree1.herokuapp.com/",
                "displayName": "Jingling",
                "github": null,
                "profileImage": null
            }
        ]
    }
