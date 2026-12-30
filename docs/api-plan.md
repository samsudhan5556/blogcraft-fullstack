# BlogCraft – API Plan

## Authentication
| Method | Endpoint | Purpose | Who can use it |
|---|---|---|---|
| POST | /api/auth/register | Create an account | Guest |
| POST | /api/auth/login | Log in | Guest |
| POST | /api/auth/logout | Log out | Logged-in user |
| GET | /api/auth/me | View own profile | Logged-in user |

## Posts
| Method | Endpoint | Purpose | Who can use it |
|---|---|---|---|
| GET | /api/posts | List published posts | Everyone |
| GET | /api/posts/:id | View a post | Everyone if published; owner if draft |
| GET | /api/posts/mine | List own posts and drafts | Logged-in user |
| POST | /api/posts | Create a post | Logged-in user |
| PUT | /api/posts/:id | Edit or publish a post | Owner |
| DELETE | /api/posts/:id | Delete a post | Owner |

## Tags
| Method | Endpoint | Purpose | Who can use it |
|---|---|---|---|
| GET | /api/tags | List all tags | Everyone |
| GET | /api/tags/:id/posts | List published posts with a tag | Everyone |
| POST | /api/tags | Create a tag | Logged-in user |

## User Permissions
| Action | Guest | Logged-in user | Post owner |
|---|---|---|---|
| Read published posts | Yes | Yes | Yes |
| Read drafts | No | No | Yes |
| Create posts and tags | No | Yes | Yes |
| Edit or delete a post | No | No | Yes |