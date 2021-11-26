    # GET: retrieve all profiles on the server paginated
    path("service/authors/", service.retrive_user_all, name="retrive_user_all"), 

    # GET: retrieve their profile
    # POST: update profile
    path("service/author/<str:author_id>/", service.retrive_user, name="retrive_user"),
    
    # GET: get a list of authors who are their followers
    path("service/author/<str:author_id>/followers", service.retrive_followers, name="retrive_followers"),
    
    # DELETE: remove a follower
    # PUT: Add a follower (must be authenticated)
    # GET check if follower
    path("service/author/<str:author_id>/followers/<str:foreign_author_id>", service.manage_followers, name="manage_followers"),

    # GET get the public post
    # POST update the post (must be authenticated)
    # DELETE remove the post
    # PUT create a post with that post_id
    path("service/author/<str:author_id>/posts/<str:post_id>", service.manage_posts, name="manage_posts"),

    # GET get recent posts of author (paginated)
    # POST create a new post but generate a post_id
    path("service/author/<str:author_id>/posts/", service.do_posts, name="do_posts"),


    # GET get comments of the post
    # POST if you post an object of “type”:”comment”, it will add your comment to the post
    path("service/author/<str:author_id>/posts/<str:post_id>/commentsaccess", service.manage_comments, name="manage_comments"),

    # GET: if authenticated get a list of posts sent to {AUTHOR_ID}
    # POST: send a post to the author
    # if the type is “post” then add that post to the author’s inbox
    # if the type is “follow” then add that follow to the author’s inbox to approve later
    # if the type is “like” then add that like to the author’s inbox
    # DELETE: clear the inbox
    path("service/author/<str:author_id>/inbox/", service.send_inbox, name="send_likes"),

    # GET a list of likes from other authors on author_id’s post post_id
    path("service/author/<str:author_id>/posts/<str:post_id>/likes", service.get_likes_post, name="get_likes_post"),

    # GET a list of likes from other authors on author_id’s post post_id comment comment_id
    path("service/author/<str:author_id>/posts/<str:post_id>/comments/<str:comment_id>/likes", service.get_likes_comment, name="get_likes_comment"),

    # GET list what public things author_id liked
    path("service/author/<str:author_id>/liked", service.get_liked, name="get_liked"),