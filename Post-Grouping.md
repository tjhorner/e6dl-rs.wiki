You can use the `--group` option to specify how you would like posts to be grouped in directories. Combined with e621's powerful search parameters, this is a powerful tool that can satisfy many scenarios, such as:

- Posts from a specified artist, grouped by different tags.
- Posts with a specified tag, grouped by pool.
- Posts from a specified artist over a certain score, grouped by file type.

To use the option, specify at least one grouping type. The valid types are:

- `pool`: Groups posts based on primary pool, in directories named `pool_{pool_id}`
- `rating`: Groups posts based on rating, in directories named `safe`, `questionable`, or `explicit`
- `artist`: Groups posts based on primary artist tag, in directories named after the artist tag
- `filetype`: Groups posts based on file type, in directories named after the file extension
- `tag:{your_tag_here}`: Groups posts based on a tag you specify, in directories named after that tag

For example, this would sort by pool then artist:

```
--group "pool" "artist"
```

Grouping priority goes from first to last specified. So, for example, if a post has both `tag_a` and `tag_b`, and your grouping in the command line is defined as `"tag:tag_a" "tag:tag_b"`, the post would fall under `tag_a` because it comes first in the list.