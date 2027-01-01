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

3. **Open a pull request.**

   ```bash
   git add -A && git commit -m "Add post: my title"
   git push -u origin HEAD
   gh pr create --fill
   ```

4. **Read the preview.** A comment on the pull request links to it. The checks look for a title, a date with a time, a description, a TL;DR, tags, a conclusion, alt text and working links. Push again to update both.

5. **Merge.** The post is live a minute or two later, and the preview is taken down.

To fix or remove a post, change or delete its file the same way.

**Public from the first push:** the branch, the pull request and the preview can all be read by anyone. Keep a draft that isn't ready for that on your machine.
