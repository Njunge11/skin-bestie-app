# Blog Analytics - Google Analytics 4 Implementation

Documentation for tracking blog engagement metrics using GA4.

## Overview

This approach uses Google Analytics 4 (already integrated) to track blog engagement. Custom events are fired client-side when users interact with posts.

## Events to Track

| User Action | Event Name | Parameters |
|-------------|------------|------------|
| Views blog post | `page_view` | Automatic (already tracked) |
| Likes a post | `reaction` | `post_id`, `post_title`, `reaction_type` |
| Comments on post | `comment` | `post_id`, `post_title` |
| Shares a post | `share` | `post_id`, `post_title`, `method` |

## GA4 Admin Setup

Before events appear in reports, register custom dimensions:

**Admin → Custom definitions → Create custom dimension**

| Dimension name | Event parameter | Scope |
|----------------|-----------------|-------|
| Post ID | `post_id` | Event |
| Post Title | `post_title` | Event |
| Reaction Type | `reaction_type` | Event |
| Share Method | `method` | Event |
| Content Type | `content_type` | Event |

Note: Takes 24 hours to start appearing after registration.

## Implementation

### 1. Type Definitions

```typescript
// src/types/gtag.d.ts
interface GtagEventParams {
  post_id?: string;
  post_title?: string;
  reaction_type?: 'like';
  method?: 'native' | 'twitter' | 'facebook' | 'copy_link';
  content_type?: 'blog_post';
}

declare global {
  interface Window {
    gtag: (
      command: 'event',
      eventName: string,
      params?: GtagEventParams
    ) => void;
  }
}

export {};
```

### 2. Analytics Helper

```typescript
// src/lib/analytics.ts
export const trackEvent = {
  reaction: (postId: string, postTitle: string) => {
    if (typeof window === 'undefined' || !window.gtag) return;

    window.gtag('event', 'reaction', {
      post_id: postId,
      post_title: postTitle,
      reaction_type: 'like',
      content_type: 'blog_post',
    });
  },

  comment: (postId: string, postTitle: string) => {
    if (typeof window === 'undefined' || !window.gtag) return;

    window.gtag('event', 'comment', {
      post_id: postId,
      post_title: postTitle,
      content_type: 'blog_post',
    });
  },

  share: (postId: string, postTitle: string, method: string) => {
    if (typeof window === 'undefined' || !window.gtag) return;

    window.gtag('event', 'share', {
      post_id: postId,
      post_title: postTitle,
      method: method,
      content_type: 'blog_post',
    });
  },
};
```

### 3. Component Integration

**Like Button:**
```typescript
'use client';

import { trackEvent } from '@/lib/analytics';

interface LikeButtonProps {
  postId: string;
  postTitle: string;
}

function LikeButton({ postId, postTitle }: LikeButtonProps) {
  const handleLike = async () => {
    // 1. Call your API to store the like
    await addReaction(postId, 'like');

    // 2. Fire GA4 event for analytics
    trackEvent.reaction(postId, postTitle);
  };

  return <button onClick={handleLike}>Like</button>;
}
```

**Comment Form:**
```typescript
'use client';

import { trackEvent } from '@/lib/analytics';

interface CommentFormProps {
  postId: string;
  postTitle: string;
}

function CommentForm({ postId, postTitle }: CommentFormProps) {
  const handleSubmit = async (content: string) => {
    // 1. Call your API to store the comment
    await createComment(postId, content);

    // 2. Fire GA4 event for analytics
    trackEvent.comment(postId, postTitle);
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

**Share Button:**
```typescript
'use client';

import { trackEvent } from '@/lib/analytics';

interface ShareButtonProps {
  postId: string;
  postTitle: string;
}

function ShareButton({ postId, postTitle }: ShareButtonProps) {
  const handleShare = async () => {
    // 1. Fire GA4 event
    trackEvent.share(postId, postTitle, 'native');

    // 2. Trigger native share or fallback
    if (navigator.share) {
      await navigator.share({
        title: postTitle,
        url: window.location.href,
      });
    } else {
      await navigator.clipboard.writeText(window.location.href);
      // Show "Link copied" toast
    }
  };

  return <button onClick={handleShare}>Share</button>;
}
```

## Data Flow

```
┌──────────────────────────────────────────────────────────────────┐
│                         User clicks "Like"                        │
└──────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
        ┌───────────────────┐       ┌───────────────────┐
        │   Your API        │       │   GA4             │
        │   POST /reactions │       │   gtag('event')   │
        └───────────────────┘       └───────────────────┘
                    │                           │
                    ▼                           ▼
        ┌───────────────────┐       ┌───────────────────┐
        │   Stores in DB    │       │   Tracks event    │
        │   - who liked     │       │   - count         │
        │   - which post    │       │   - trends        │
        │   - timestamp     │       │   - by post_id    │
        └───────────────────┘       └───────────────────┘
                    │                           │
                    ▼                           ▼
        ┌───────────────────┐       ┌───────────────────┐
        │   Shows "47 likes"│       │   GA4 Dashboard   │
        │   on the post     │       │   analytics       │
        └───────────────────┘       └───────────────────┘
```

## Viewing Analytics in GA4

### Events Report

**Reports → Engagement → Events**

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Events                                                    Last 28 days │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Event name          Event count    Users    Events per user            │
│  ─────────────────────────────────────────────────────────────────────  │
│  page_view              12,847      3,241         3.96                  │
│  scroll                  8,392      2,876         2.92                  │
│  reaction                  847        412         2.06                  │
│  comment                   193        147         1.31                  │
│  share                     284        201         1.41                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Pages Report (Blog Filtered)

**Reports → Engagement → Pages and screens**

Filter: `Page path starts with /blog/`

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Pages and screens                      Filter: /blog/*    Last 28 days │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Page path                    Views    Users   Avg time    Bounce rate  │
│  ─────────────────────────────────────────────────────────────────────  │
│  /blog/skincare-routine-101   2,341      892     3:42         34.2%     │
│  /blog/winter-skin-tips       1,876      654     2:58         41.8%     │
│  /blog/acne-myths-debunked    1,243      521     4:12         28.4%     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Custom Exploration (Per-Post Engagement)

**Explore → Free form**

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Exploration: Blog Engagement by Post                      Last 28 days │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Dimensions: post_id, post_title                                        │
│  Metrics: reaction (count), comment (count), share (count)              │
│                                                                         │
│  Post Title                   Reactions   Comments   Shares    Total    │
│  ─────────────────────────────────────────────────────────────────────  │
│  Skincare Routine 101             127         34        52       213    │
│  Winter Skin Tips                  98         28        41       167    │
│  Acne Myths Debunked              112         42        38       192    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Realtime

**Reports → Realtime**

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Realtime                                              Last 30 minutes  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Users right now: 23                                                    │
│                                                                         │
│  Events (last 30 min)          Count                                    │
│  ─────────────────────────────────────                                  │
│  page_view                       47                                     │
│  reaction                         8                                     │
│  share                            3                                     │
│  comment                          2                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## WordPress Permalink Setup

For clean GA4 filtering, set WordPress permalinks to use `/blog/` prefix:

**WordPress Admin → Settings → Permalinks → Custom Structure:**
```
/blog/%postname%/
```

Then filter in GA4 with: `Page path starts with /blog/`

## Scope Summary

| Task | Scope |
|------|-------|
| Type definitions (`gtag.d.ts`) | Small |
| Analytics helper (`analytics.ts`) | Small |
| Integrate in Like button | Small |
| Integrate in Comment form | Small |
| Integrate in Share button | Small |
| GA4 custom dimensions setup | Small (admin UI) |

**No backend changes required.** GA4 events fire client-side only.

## Limitations

| What GA4 Does NOT Provide |
|---------------------------|
| User-level tracking (tied to your user profiles) |
| Displaying counts on posts ("47 likes") |
| The actual comment content |
| Which specific user did what |
| Ability to moderate/delete |
| Raw data export (free tier has sampling) |

These require your API - GA4 is for aggregate analytics only.

## References

- [GA4 Set up events](https://developers.google.com/analytics/devguides/collection/ga4/events)
- [GA4 Events report](https://support.google.com/analytics/answer/12926615)
- [GA4 Event parameters](https://developers.google.com/analytics/devguides/collection/ga4/event-parameters)
- [GA4 About events](https://support.google.com/analytics/answer/9322688)
