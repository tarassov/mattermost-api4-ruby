# mattermost-api4-ruby

Mattermost API v4 client for ruby

## Installation

Requires Ruby 3.0 or later.

Add this line to your application's Gemfile:

```ruby
gem 'mattermost-api4-ruby'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install mattermost-api4-ruby

## Usage

The client uses API v4 for REST and WebSocket connections.

```ruby
client = Mattermost.new_client('https://mattermost.example.com')
```

an example using ruby mattermost api : https://gist.github.com/mqu/7a918ed76a4af5e698fdb5da71553187

## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `rake spec` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`. To release a new version, update CHANGELOG.md by `bundle exec github_changelog_generator --future-release=<new version> maruTA-bis5/mattermost-api4-ruby`, update the version number in gemspec, and then run `bundle exec rake release`, which will create a git tag for the version, push git commits and tags, and push the `.gem` file to [rubygems.org](https://rubygems.org).

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/maruTA-bis5/mattermost-api4-ruby.


## License

The gem is available as open source under the terms of the [MIT License](http://opensource.org/licenses/MIT).

