GET a list of likes from other authors on author_id’s post post_id\
URL: `https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/posts/<str:post_id>/likes`

GET a list of likes from other authors on author_id’s post post_id comment comment_id\
URL: `https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/posts/<str:post_id>/comments/<str:comment_id>/likes`

Example:

    {
        "type": "like"
        "data": [
            {
                "@context": "https://www.w3.org/ns/activitystreams",
                "summary": "Lara Croft likes your post",         
                "type": "like",
                "author": {
                    "type": "author",
                    "id": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                    "url": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                    "host": "https://glowing-palm-tree1.herokuapp.com/",
                    "displayName": "Lara Croft",
                    "github": "http://github.com/laracroft",
                    "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
                },
                "object": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
            }
        ]
    }


GET list what public things author_id liked\
URL: `https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/liked`

Example:

    {
        "type": "liked",
        "data": [
            {
                "type": "liked",
                "items": [
                    {
                        "@context": "https://www.w3.org/ns/activitystreams",
                        "summary": "Lara Croft likes your post",         
                        "type": "like",
                        "author": {
                            "type": "author",
                            "id": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                            "url": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                            "host": "https://glowing-palm-tree1.herokuapp.com/",
                            "displayName": "Lara Croft",
                            "github": "http://github.com/laracroft",
                            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
                        },
                        "object": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
                    }
                ]
            }
        ]
    }
