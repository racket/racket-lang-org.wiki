*NOTE:* These are the steps I used. There's probably a more official way, so edits welcome.

- install `frog`
- navigate to `blog` directory
- add post: `raco frog -n "New Post Title"`
- edit post (removing `DRAFT` tag)
- compile `.css.pp` files: `racket all.rkt` (from `blog` directory)
  - break out when it asks to delete files
  - skipping this step results in preview not using the proper css files
- preview: `raco frog -bp` or `raco frog -bs`
  - `-b` = "build"
  - `-p` = "preview" = start web server and open browser
  - `-s` = "serve" = start web server (use if browser page already open)