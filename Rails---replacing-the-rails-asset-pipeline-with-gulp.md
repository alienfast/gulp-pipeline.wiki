**work in progress**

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


## References
- https://unboxed.co/blog/replacing-the-asset-pipeline-with-gulp/