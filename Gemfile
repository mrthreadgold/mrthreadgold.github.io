source "https://rubygems.org"

# Matches the Jekyll version and plugins GitHub Pages uses to build the site.
# Preview locally with: bundle exec jekyll serve
gem "github-pages", "~> 232", group: :jekyll_plugins

# Windows and JRuby do not include zoneinfo files.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1", :platforms => [:mingw, :x64_mingw, :mswin]

# Needed by `jekyll serve` on Ruby 3+
gem "webrick", "~> 1.9"
