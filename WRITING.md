# Write a post

1. **Start a branch.**

   ```bash
   git switch master && git pull
   git switch -c post/my-title
   cp _templates/post.md _posts/2027-01-31-my-title.md
   ```

   The rest of the file name, after the date, becomes the post's address, `/blog/my-title/`. Set `date` in the post to the same day plus the time you created it. This prints it:

   ```bash
   TZ=Asia/Ho_Chi_Minh date '+%Y-%m-%d %H:%M:%S %z'
   ```

   The blog page sorts by this time, and the newest post gets the big banner. Without it, posts from the same day sort by file name.

2. **Write.** Keep the order: title, TL;DR, details, conclusion. `tags` are the post's topics: reuse one already listed on `/blog/topics/` when it fits, lower case with dashes (`kv-cache`). Put pictures and clips in `assets/posts/my-title/`. Keep video under about 20 MB, or link to YouTube.

   **Know the reader first:** before the title, finish this sentence in your notes: "This post is for [who], who is [in what situation], and after reading it they can [do what]." One reader per post. It decides the words you use, how much you explain and where you share it. For example: "This post is for someone who builds an app on an LLM API, who sees no cached tokens on the bill, and after reading it they can find the line that breaks the cache."

   **Help people find it:**

   - Each post has one main search phrase, in the words a reader would type. No two posts share the same one.
   - The title names the topic in its first 60 characters or so. It can still be a fact, a mistake, a myth, a question or an upgrade.
   - The description and the first TL;DR point answer the question directly. Use the phrase where it fits, and don't repeat it to please a search engine.

   **Make the share picture:** `image` is what people see when the link is shared. Make a PNG of 1200 × 630, a simpler version of the cover with text at least 44 pixels high, so it can be read on a phone. Draw it as `share.svg` next to the cover (copy one from another post), export it with this command, and describe it in `alt`. Keep both files, and export again when the drawing changes. `cover` can stay an SVG.

   ```bash
   cd assets/posts/my-title
   chromium --headless --hide-scrollbars --window-size=1200,630 --virtual-time-budget=10000 --screenshot=share.png share.svg
   ```

   **Give it a place:** add the post's address to its series in `_data/series.yml`. The box under the TL;DR, the part numbers and the lists on the blog page come from that file.

3. **Open a pull request.**

   ```bash
   git add -A && git commit -m "Add post: my title"
   git push -u origin HEAD
   gh pr create --fill
   ```

4. **Read the preview.** A comment on the pull request links to it. The checks look for a title, a date with a time, a description, a TL;DR, tags, a share picture, a conclusion, alt text and working links. Push again to update both.

5. **Merge.** The post is live a minute or two later, and the preview is taken down.

To fix or remove a post, change or delete its file the same way. After a change a reader would notice, set `last_modified_at` under `date`, in the same format, and leave `date` alone.

**Public from the first push:** the branch, the pull request and the preview can all be read by anyone. Keep a draft that isn't ready for that on your machine.
