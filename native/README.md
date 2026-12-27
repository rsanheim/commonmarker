# Commonmarker native builds

This fork builds Commonmarker for Apple Silicon and glibc Linux (x86_64 and arm64). Its
platform gems include Ruby 4.1 alongside the Ruby 3.2–4.0 extensions. They use upstream's
`rb-sys-dock`, Rake tasks, gemspec and loader. The fourth version component identifies the
fork build. [Build 52164086554](https://github.com/rsanheim/commonmarker/actions/runs/52164086554)
produced the three gems for 3.1.0.1.

## Use in a project

Keep your usual default source and scope this index to Commonmarker in the Gemfile.

```ruby
gem "commonmarker", "3.1.0.1", source: "https://raw.githubusercontent.com/rsanheim/commonmarker/native-3.1.0.1/native/"
```

```sh
bundle lock --add-platform arm64-darwin x86_64-linux aarch64-linux
bundle install
bundle exec ruby -rcommonmarker -e 'puts Commonmarker.to_html("**hello**")'
```

Commit the lockfile with all three checksums. Leave `force_ruby_platform` disabled. Bundler's
`github:` option checks out the source gemspec and compiles the extension. The static index
offers only precompiled gems. The Linux binaries require glibc, including on arm64.

## Rebuild

A new Ruby 4.1 patch release normally loads the same `lib/commonmarker/4.1/` extension.
Try the existing gem on that release first. If a rebuild is necessary, increment the last
component in `lib/commonmarker/version.rb`. To target newer headers, update the dock base in
`script/dock-image` to a release containing them. The script uses the upstream rb-sys recipe
with a newer base because [the published image uses preview headers](https://github.com/oxidize-rb/rb-sys/issues/819).

Push the build branch and check **Test Build**. After all load checks pass, download the
three platform gems from the same run.

```sh
gh run download RUN_ID -R rsanheim/commonmarker --pattern 'gem-*' --dir pkg/download
gem install rubygems-generate_index -v 1.2.0 --no-document
native/index pkg/download/gem-*/*.gem
```

For a local build, use a clean checkout with Docker, Bundler and rb_sys. Repeat this for
`arm64-darwin`, `x86_64-linux` and `aarch64-linux`. Keep each platform's output separate.
Only pass native packages to `native/index`.

```sh
platform=arm64-darwin
mkdir -p tmp
script/dock-image "$platform" > tmp/commonmarker-dock.env
set -a
source tmp/commonmarker-dock.env
set +a
bundle exec rb-sys-dock --platform "$platform" --build
```

Serve `native/` locally over HTTP and test a frozen bundle on each target before publishing.
Commit the index and binaries together and tag that commit as `native-VERSION`. Use a new tag
and Gemfile URL for every release. Replacing an existing gem would invalidate locked checksums.
