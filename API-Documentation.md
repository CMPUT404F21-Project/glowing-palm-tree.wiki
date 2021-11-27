## List of API endpoints

Please browse through the GitHub Wiki pages for details of each endpoint

    # GET: retrieve all profiles on the server paginated
    https://glowing-palm-tree1.herokuapp.com/service/authors/

    # GET: retrieve their profile
    # POST: update profile
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/
    
    # GET: get a list of authors who are their followers
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/followers
    
    # DELETE: remove a follower
    # PUT: Add a follower (must be authenticated)
    # GET check if follower
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/followers/<str:foreign_author_id>

    # GET get the public post
    # POST update the post (must be authenticated)
    # DELETE remove the post
    # PUT create a post with that post_id
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/posts/<str:post_id>

    # GET get recent posts of author (paginated)
    # POST create a new post but generate a post_id
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/posts/


    # GET get comments of the post
    # POST if you post an object of “type”:”comment”, it will add your comment to the post
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/posts/<str:post_id>/commentsaccess

    # GET: if authenticated get a list of posts sent to {AUTHOR_ID}
    # POST: send a post to the author
    # if the type is “post” then add that post to the author’s inbox
    # if the type is “follow” then add that follow to the author’s inbox to approve later
    # if the type is “like” then add that like to the author’s inbox
    # DELETE: clear the inbox
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/inbox/

    # GET a list of likes from other authors on author_id’s post post_id
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/posts/<str:post_id>/likes

    # GET a list of likes from other authors on author_id’s post post_id comment comment_id
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/posts/<str:post_id>/comments/<str:comment_id>/likes

    # GET list what public things author_id liked
    https://glowing-palm-tree1.herokuapp.com/service/author/<str:author_id>/liked
