#### How to restrict user access to Analytics page?

Well, it depends on what authorization mechanism you are using. 

##### Devise:

```ruby
# config/routes.rb

audit_rails_constraint = lambda do |request|
  request.env['warden'].authenticate? && request.env['warden'].user.admin?
end

# Later, update mounting of the audit_rails engine to use constraint:

constraints audit_rails_constraint do
  mount AuditRails::Engine, at: "audit_rails"
end
```


##### CanCan ability:


```ruby
# config/initializers/audit_rails.rb
class CanAccessAuditRails
  def matches?(request)
    user = request.env['warden'].user
    return false if user.blank?
    Ability.new(user).can? :manage, AuditRails
  end
end


# config/routes.rb
constraints CanAccessAuditRails.new do
  mount AuditRails::Engine, at: "audit_rails"
end
```

Courtesy: [Pro-tip](https://coderwall.com/p/o0nhuq/restricting-access-to-a-rails-engine)

If this doesn't work, please create an [issue](https://github.com/gouravtiwari/audit_rails/issues), with errors/stacktrace.
