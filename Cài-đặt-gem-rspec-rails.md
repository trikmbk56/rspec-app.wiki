* **Add gem to Gemfile and bundle**  
```ruby
group :development, :test do
  gem 'rspec-rails', '~> 3.4'
end
```
* **Tạo thư muc spec/ và các helper cần thiết bằng lệnh**
```
rails generate rspec:install
```
* **Sau đó bắt đầu viết test cho model, request, controller, ...**
* **Chạy toàn bộ test trong spec**
```
bundle exec rspec
```
* **Chạy test từng phần**
```
# Run only model specs
bundle exec rspec spec/models

# Run only specs for AccountsController
bundle exec rspec spec/controllers/accounts_controller_spec.rb
```
