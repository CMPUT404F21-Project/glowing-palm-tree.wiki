For the remote servers connection, our server renders webpages while it requests information from other servers, examples:

1) exploring remote authors, our server renders the "browseAuthor" page while it sends GET to all connected remote servers, and then shows the responses information (authors) on the page.

2) getting posts from remote servers

3) posting comments to remote servers

4) sending Follow requests to remote servers

5) sending Like requests to remote posts

For sharing posts, after authors click the share button, our server creates the HTML component for share action while it resolves the friend lists, and then unhides the confirm button for the authors to share posts.
