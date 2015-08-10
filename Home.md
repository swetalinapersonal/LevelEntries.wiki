Feature: As a user, I should be able to create level entries and view monthly reports.

Scenario: Validation of user able to create level entry and view monthly report

Given user is on login page 
When user provides mailid and password and click submit
When it navigates to level entries page
And click on levels which is present on left panel
When it navigates to level entries list page
When click on Add New option
And provide single integer value in level field
When click submit
When it navigates to level entries list page.
And click on report present in left panel
When report opens with report list, monthly and daily option
When click on monthly option
Then monthly report list should come



Given /^user is on login page$/ do
visit "http://damp-sands-8561.herokuapp.com/users/sign_in"
end
When /^user provides mailid and password and click submit$/ do

fill_in('user_email', :with => 'setalinamohapatra@gmail.com')
fill_in('user_password', :with => 'codetheoryio')
click_button('Log in')
end
When /^it navigates to level entries page$/ do
page.should have_content 'Signed in successfully.'
end
And /^click on levels which is present on left panel$/ do
click_link 'Levels'
end
When /^it navigates to level entries list page$/ do
page.should have_content 'Level Entries'
end
When /^click on Add New option$/ do
click('Add new')
end
And /^provide single integer value in level field$/ do
fill_in('entry_level', :with => '1')
end
When /^click submit$/ do
click_button('Submit')
end
When /^it navigates to level entries list page.$/ do
page.should have_content 'Recent Entries'
end
And /^click on report present in left panel$/ do
click_link 'Reports'
end
When /^report opens with report list, monthly and daily option$/ do
page.should have_content 'Level Reports'
end
When /^click on monthly option$/ do
click_link 'Monthly'
end
Then /^monthly report list should come$/ do
page.should have_xpath('//h3[contains(text(), 'Monthly Report')]')
end