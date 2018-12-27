To test a headless policy, instead of passing in an object to validate, pass a symbol corresponding to the singular form of the policy being tested. IE, if you have a headless DashboardPolicy, then:

````
test "index? should allow admin" do
     assert_permit users(:admin), :dashboard, index?
end
````