GET get comments of the post\
POST if you post an object of “type”:”comment”, it will add your comment to the post\
URL: `https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/posts/<str:post_id>/commentsaccess`

Example:

{
    "type":"comments",
    "page":1,
    "size":5,
    "post":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
    "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments"
    "comments":[
        {
            "type":"comment",
            "author":{
                "type":"author",
                # ID of the Author (UUID)
                "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                # url to the authors information
                "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                "host":"http://127.0.0.1:5454/",
                "displayName":"Greg Johnson",
                # HATEOS url for Github API
                "github": "http://github.com/gjohnson",
                # Image from a public domain
                "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
            },
            "comment":"Sick Olde English",
            "contentType":"text/markdown",
            # ISO 8601 TIMESTAMP
            "published":"2015-03-09T13:07:04+00:00",
            # ID of the Comment (UUID)
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments/f6255bb01c648fe967714d52a89e8e9c",
        }
    ]
}
