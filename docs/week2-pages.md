# BlogCraft – Application Pages

## 1. Home Page (Post List)
The landing page, where visitors can browse all published articles.

Contents:
- Navigation Bar
- Search Box
- Blog Post Cards, each showing:
  - Cover Image
  - Title
  - Writer's Name
  - Brief Summary
  - Read More Button

## 2. Post Detail Page
Shows the full article that the reader selected.

Contents:
- Article Title
- Cover Image
- Writer Information
- Date of Publication
- Complete Article Text
- Back to Home Button

## 3. Editor Page (Write)
The workspace for writing new posts and updating existing ones.

Contents:
- Title Input
- Writing Area
- Text Formatting Toolbar
- Image Upload Option
- Live Preview
- Save Draft Button
- Publish Button

## 4. My Posts Page
Lets a logged-in user manage their own articles.

Contents:
- List of Published Posts
- List of Drafts
- View Button
- Edit Button
- Delete Button

## 5. Login / Register Page
Lets new users sign up and existing users sign in.

Register:
- Full Name
- Email Address
- Password
- Confirm Password
- Register Button

Login:
- Email Address
- Password
- Login Button
- Forgot Password Link

## ERD

A User has many Posts. Posts and Tags are many-to-many. A Post's status is draft or published.

![BlogCraft ERD](erd/blogcraft-erd.png)