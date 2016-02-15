**work in progress**
**additional gem coming soon to fill the gap and remove sprockets**

1. Turn off the asset pipeline

    ```ruby
    config.assets.enabled = false
    ```
1. Turn off asset generation

    ```ruby
    config.generators do |g|
      g.assets false
    end
    ```

1. Remove unneeded gems such as:
    - rails-jquery
    - rails-sass
    - rails-less
    - uglifier
    - therubyracer

1. Remove `require 'rails/all'` from your `application.rb` and replace with `require 'gulp/pipeline/rails/all_except_sprockets'`


## References
- http://blog.bugsnag.com/replacing-the-rails-asset-pipeline-with-gulp
- https://unboxed.co/blog/replacing-the-asset-pipeline-with-gulp/