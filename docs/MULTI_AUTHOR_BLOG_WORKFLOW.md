# Multi-Author Blog Workflow

Documentation for guest author blog submissions on SkinBestie.

## Overview

Guest writers can submit blog posts for review. Benji (admin) approves and publishes them. This uses **WordPress built-in functionality** - no plugins required.

## User Roles

| Role | Can Do | Cannot Do |
|------|--------|-----------|
| **Administrator** (Benji) | Full control, publish/edit all posts, manage users | - |
| **Editor** | Publish/edit all posts, moderate comments | Manage plugins/settings |
| **Author** | Write and publish own posts only | Edit others' posts |
| **Contributor** (Guest writers) | Write posts, submit for review | Publish, edit after submission |
| **Subscriber** | Read content, manage own profile | Write posts |

## Submission Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  1. INVITE                                                       │
│     Benji creates WordPress account for guest writer             │
│     Assigns "Contributor" role                                   │
│     Sends login credentials to guest                             │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  2. WRITE                                                        │
│     Guest writer logs into WordPress admin                       │
│     Creates new post (Posts → Add New)                           │
│     Writes content, adds images                                  │
│     Post status: "Draft"                                         │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  3. SUBMIT                                                       │
│     Guest clicks "Submit for Review" button                      │
│     Post status changes: "Draft" → "Pending Review"              │
│     Guest can no longer edit the post                            │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  4. REVIEW                                                       │
│     Benji sees post in admin (Posts → All Posts → Pending)       │
│     Reviews content for quality/accuracy                         │
│     Edits if needed                                              │
└─────────────────────────────────────────────────────────────────┘
                              ↓
          ┌─────────────────┴─────────────────┐
          ↓                                   ↓
┌─────────────────────┐             ┌─────────────────────┐
│  5a. APPROVE        │             │  5b. REQUEST CHANGES│
│  Benji clicks       │             │  Benji contacts     │
│  "Publish"          │             │  guest writer       │
│  Post goes live     │             │  (outside WordPress)│
└─────────────────────┘             └─────────────────────┘
```

## WordPress Admin Locations

### For Benji (Admin)

- **Create user:** Users → Add New → Set role to "Contributor"
- **View pending posts:** Posts → All Posts → Click "Pending" filter
- **Publish post:** Open post → Click "Publish" button

### For Guest Writers (Contributor)

- **Login:** `https://[wordpress-url]/wp-admin`
- **Create post:** Posts → Add New
- **Submit:** Click "Submit for Review" (replaces Publish button for Contributors)

## Post Statuses

| Status | Description |
|--------|-------------|
| Draft | Work in progress, only visible to author |
| Pending Review | Submitted, waiting for admin approval |
| Published | Live on the site |
| Scheduled | Set to publish at future date |
| Private | Only visible to admins/editors |

## What Contributors CAN Do

- Write new posts
- Save drafts
- Submit posts for review
- Upload media (images) - if enabled in WordPress settings
- View their own posts
- Edit their own drafts (before submission)

## What Contributors CANNOT Do

- Publish posts directly
- Edit posts after submission
- Edit or delete published posts
- Edit other users' posts
- Access site settings
- Install plugins/themes
- Manage other users

## Optional Plugin Enhancements

Only needed if you want additional features:

| Feature | Plugin |
|---------|--------|
| Frontend submission form (no WP login required) | WPForms, User Submitted Posts, Jedit Frontend |
| Email notifications on submission | PublishPress Notifications, Better Notifications |
| Custom workflow statuses | PublishPress |
| Multiple authors per post | PublishPress Authors |
| In-editor commenting/feedback | Multicollab |
| Editorial calendar | PublishPress, CoSchedule |

## Security Considerations

- Use strong passwords for contributor accounts
- Consider Two-Factor Authentication plugin
- Regularly audit user accounts (remove inactive contributors)
- Contributors cannot access sensitive site settings
- Media uploads can be restricted per role if needed

## Headless WordPress Note

This workflow happens entirely in WordPress admin. The Next.js frontend will:
1. Fetch published posts via GraphQL (existing `wpFetch`)
2. Only published posts are returned (drafts/pending are excluded by default)
3. No frontend changes needed for this workflow

The cache revalidation webhook (`/api/revalidate`) will clear the cache when new posts are published.
