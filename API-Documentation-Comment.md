GET get comments of the post\
POST if you post an object of “type”:”comment”, it will add your comment to the post\
URL: `https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/posts/<str:post_id>/commentsaccess`

Example:

    {
        "type": "comments",
        "page":1,
        "size":5,
        "post": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
        "id": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments"
        "data": [
            {
                "type": "comment",
                "author": {
                    "type": "author",
                    "id": "https://glowing-palm-tree1.herokuapp.com/service/author/8e8a75ab-5eaa-47c9-a7d3-8f6fede1a8b1",
                    "url": "https://glowing-palm-tree1.herokuapp.com/service/author/8e8a75ab-5eaa-47c9-a7d3-8f6fede1a8b1",
                    "host": "https://glowing-palm-tree1.herokuapp.com/",
                    "displayName": "Greg Johnson",
                    "github": "http://github.com/gjohnson",
                    "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
                },
                "comment": "Sick Olde English",
                "contentType": "text/markdown",
                # ISO 8601 TIMESTAMP
                "published": "2015-03-09T13:07:04+00:00",
                # ID of the Comment (UUID)
                "id": "https://glowing-palm-tree1.herokuapp.com/service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments/f6255bb01c648fe967714d52a89e8e9c",
            }
        ]
    }
