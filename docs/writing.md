# Writing a post

Create `src/content/blog/your-slug/index.md` and start with:

    ---
    title: "The question I want to answer"
    description: "One sentence on what I looked at."
    date: "2026-12-04"
    draft: true
    tags: ["kvm"]
    ---

    What did I expect?
    What did I check?
    What did I find?
    What still isn't clear?

Keep `draft: true` until you want the article listed. Drafts are excluded from
the published site and RSS, but source files in a public Git repository are
still public. Keep unfinished work off the public repository if it’s private.

For a first post, pick one guest-visible Arm64 feature and trace what
`-cpu host` exposes. Record the QEMU and kernel versions, cite the public code
you read, and use one observation you can explain. The point is what you
learned, not covering every feature.

Preview with `npm run dev`. When you’re satisfied, remove `draft: true` and
run `npm run build`. The homepage, Writing index, and RSS will pick it up.
