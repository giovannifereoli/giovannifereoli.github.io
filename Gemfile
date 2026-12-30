source "https://rubygems.org"

# Mirrors the GitHub Pages build: Jekyll 3.10 plus the whitelisted plugins
# (jekyll-remote-theme, jekyll-feed, jekyll-sitemap, jekyll-include-cache, ...).
# The theme itself (Minimal Mistakes) is pulled through `remote_theme` in _config.yml.
gem "github-pages", group: :jekyll_plugins

# Needed by `jekyll serve` on Ruby 3+.
gem "webrick", "~> 1.8"

# Windows and JRuby do not ship zoneinfo files.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Faster file watching on Windows.
gem "wdm", "~> 0.1", platforms: [:mingw, :x64_mingw, :mswin]
