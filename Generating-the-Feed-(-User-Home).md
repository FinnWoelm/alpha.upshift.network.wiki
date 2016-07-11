# Generating the Feed (User's home page)

This is a challenge because generating the feed of the most recent posts for a user involves the following steps:

1. Get all `friends` from user
2. Get all `posts` where `post.author_id` is one of the user's friends, sort in descending order by date of creation, and limit to roughly 30 results<sup>[1](#fn_limit_30_results)</sup>
3. Get all `comments` where `comment.post_id` is one of the ~ 30 posts we just loaded, sort in descending order by date of creation, and limit to roughly 3 results
4. Get `count` of all `likes` and `shares` where `likes.post_id` or `shares.post_id` is one of the posts we just loaded
5. Get `count` of all `likes` where `likes.comment_id` is one of the comments we just loaded
6. Get `name`, `link`, and `picture` for each `user.id` that matches either `post.author_id` or `comment.author_id` of those we just loaded

To execute this query more efficiently, we will use PostgreSQL table joins. In order to minimize the amount of times we need to execute this query, we will leverage caching using Redis.

## Caching with Redis

We will cache a user's feed with Redis. Redis is a document-store, so it is very
fast at retrieving data - but it is not a good choice for permanently storing
complex and related models.

Every user will have a hash of their feed associated with their id.

We will use the `last_updated` variable to know when the user's feed was last
cached and refreshed. When we fetch new posts, comments, and likes, we will know
to search only for items that have been added since that time.

~~~ json
{
  last_updated: 'time',
  posts: [
    {post_id: 1,
      author: 14,
      content: 'content of the post',
      comments: [
        {comment_id: 67,
          author: 16
          content: 'content of the comment',
          likes: [
            {user: 13},
            {user: 15},
            {...}
          ],
        },
        {...}
      ]
      likes: [
        {user: 1},
        {user: 2},
        {...}
      ]
    }
  ]
}
~~~

### Open Questions

**Using browser cache instead of Redis**  
Could we use the browser cache to store this data rather than Redis? This could
be problematic with users who frequently clear their cache (and problematic for
us since we'll have to fetch a fresh copy of the data each time), but it could
allow us to avoid using Redis. Not using Redis means better server performance.

## PostgreSQL Table Joins

Resources:
* http://guides.rubyonrails.org/active_record_querying.html#joining-tables
* http://www.postgresqltutorial.com/postgresql-left-join/


## Additional Resources:

- [**Why you should never use MongoDB** by Sarah Mei](http://www.sarahmei.com/blog/2013/11/11/why-you-should-never-use-mongodb/)  
How Diaspora made a big mistake using a document database rather than a
relational one.
* How Ello did it: http://mikepackdev.com/blog_posts/40-5-early-lessons-from-rapid-high-availability-scaling-with-rails
* [Write-based fan-out (push) vs read-based fan-out (pull): Comparing Twitter and Facebook](http://rubanm.tumblr.com/post/59561467766/write-based-fan-out-vs-read-based-fan-out)

***



**Footnotes:**

<a name="fn_limit_30_results">1</a>: We do not need more than 30 results at once. We can always load more when the user scrolls to the bottom of the feed.
