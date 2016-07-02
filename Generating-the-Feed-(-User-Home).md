# Generating the Feed (User's home page)

This is a challenge because generating the feed of the most recent posts for a user involves the following steps:

1. Get all `friends` from user
2. Get all `posts` where `post.author_id` is one of the user's friends, sort in descending order by date of creation, and limit to roughly 30 results<sup>[1](#fn_limit_30_results)</sup>
3. Get all `comments` where `comment.post_id` is one of the ~ 30 posts we just loaded, sort in descending order by date of creation, and limit to roughly 3 results
4. Get `count` of all `likes` and `shares` where `likes.post_id` or `shares.post_id` is one of the posts we just loaded
5. Get `count` of all `likes` where `likes.comment_id` is one of the comments we just loaded
6. Get `name`, `link`, and `picture` for each `user.id` that matches either `post.author_id` or `comment.author_id` of those we just loaded

To execute this query more efficiently, we will use PostgreSQL table joins. In order to minimize the amount of times we need to execute this query, we will leverage caching using Redis.

## PostgreSQL Table Joins

Resources:
* http://guides.rubyonrails.org/active_record_querying.html#joining-tables
* http://www.postgresqltutorial.com/postgresql-left-join/


## Additional Resources:
* How Ello did it: http://mikepackdev.com/blog_posts/40-5-early-lessons-from-rapid-high-availability-scaling-with-rails
* [Write-based fan-out (push) vs read-based fan-out (pull): Comparing Twitter and Facebook](http://rubanm.tumblr.com/post/59561467766/write-based-fan-out-vs-read-based-fan-out)

***



**Footnotes:**

<a name="fn_limit_30_results">1</a>: We do not need more than 30 results at once. We can always load more when the user scrolls to the bottom of the feed.