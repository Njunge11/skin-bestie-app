# Blog Analytics - In-House Implementation

Documentation for building blog engagement analytics within your own infrastructure.

## Overview

This approach stores all analytics data in your external API backend, giving you full control over data, custom queries, and an in-app dashboard. No dependency on Google Analytics.

## Metrics Tracked

| Metric | Description |
|--------|-------------|
| Views | Page views per post (with deduplication) |
| Unique Views | Distinct users/sessions per post |
| Reactions | Likes per post |
| Comments | Comment count per post |
| Shares | Share button clicks per post |
| Engagement Rate | (reactions + comments + shares) / views × 100 |

## Database Schema

```sql
-- Track post views
CREATE TABLE post_views (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  post_id         VARCHAR(255) NOT NULL,
  user_profile_id UUID REFERENCES user_profiles(id) ON DELETE SET NULL,
  session_id      VARCHAR(255),  -- For anonymous visitor deduplication
  created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

  -- Indexes for aggregation queries
  INDEX idx_post_views_post_id (post_id),
  INDEX idx_post_views_created_at (created_at),
  INDEX idx_post_views_session (post_id, session_id)
);

-- Track reactions (already planned for comments/likes feature)
CREATE TABLE reactions (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  post_id         VARCHAR(255) NOT NULL,
  user_profile_id UUID NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  type            VARCHAR(50) DEFAULT 'like',
  created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

  -- Prevent duplicate likes
  UNIQUE(post_id, user_profile_id, type),
  INDEX idx_reactions_post_id (post_id)
);

-- Track comments (already planned for comments/likes feature)
CREATE TABLE comments (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  post_id         VARCHAR(255) NOT NULL,
  user_profile_id UUID NOT NULL REFERENCES user_profiles(id) ON DELETE CASCADE,
  content         TEXT NOT NULL,
  created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at      TIMESTAMP WITH TIME ZONE,

  INDEX idx_comments_post_id (post_id),
  INDEX idx_comments_created_at (created_at)
);

-- Track shares
CREATE TABLE shares (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  post_id         VARCHAR(255) NOT NULL,
  user_profile_id UUID REFERENCES user_profiles(id) ON DELETE SET NULL,
  method          VARCHAR(50),  -- 'twitter', 'facebook', 'copy_link', 'native'
  created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

  INDEX idx_shares_post_id (post_id),
  INDEX idx_shares_created_at (created_at)
);
```

## API Endpoints

### Tracking Endpoints

```
POST /api/analytics/views
POST /api/analytics/shares
```

**POST /api/analytics/views**
```json
// Request
{
  "post_id": "123",
  "session_id": "abc-def-ghi"  // Optional, for anonymous dedup
}

// Response
{ "success": true }
```

**POST /api/analytics/shares**
```json
// Request
{
  "post_id": "123",
  "method": "twitter"
}

// Response
{ "success": true }
```

### Aggregation Endpoints

```
GET /api/analytics/summary
GET /api/analytics/posts
GET /api/analytics/posts/:id
GET /api/analytics/trending
```

**GET /api/analytics/summary?period=30d**
```json
{
  "period": "30d",
  "total_views": 8203,
  "unique_visitors": 3241,
  "total_reactions": 847,
  "total_comments": 193,
  "total_shares": 284,
  "avg_engagement_rate": 6.2
}
```

**GET /api/analytics/posts?period=30d&limit=10**
```json
{
  "period": "30d",
  "posts": [
    {
      "post_id": "123",
      "views": 2341,
      "unique_views": 892,
      "reactions": 127,
      "comments": 34,
      "shares": 52,
      "engagement_rate": 9.1
    },
    ...
  ]
}
```

**GET /api/analytics/posts/:id?period=30d**
```json
{
  "post_id": "123",
  "period": "30d",
  "views": 2341,
  "unique_views": 892,
  "reactions": 127,
  "comments": 34,
  "shares": 52,
  "engagement_rate": 9.1,
  "views_by_day": [
    { "date": "2025-01-01", "views": 142 },
    { "date": "2025-01-02", "views": 98 },
    ...
  ]
}
```

**GET /api/analytics/trending?period=7d&limit=5**
```json
{
  "period": "7d",
  "posts": [
    { "post_id": "456", "title": "Retinol Guide", "engagement_score": 231 },
    { "post_id": "123", "title": "Skincare 101", "engagement_score": 213 },
    ...
  ]
}
```

## Backend Implementation

### Repository Layer

```typescript
// analytics.repository.ts
export class AnalyticsRepository {
  async recordView(postId: string, userId?: string, sessionId?: string) {
    // Deduplicate: one view per session per post
    const existing = await db.query(
      `SELECT id FROM post_views
       WHERE post_id = $1 AND session_id = $2
       AND created_at > NOW() - INTERVAL '1 hour'`,
      [postId, sessionId]
    );

    if (existing.rows.length === 0) {
      await db.query(
        `INSERT INTO post_views (post_id, user_profile_id, session_id)
         VALUES ($1, $2, $3)`,
        [postId, userId, sessionId]
      );
    }
  }

  async recordShare(postId: string, userId?: string, method?: string) {
    await db.query(
      `INSERT INTO shares (post_id, user_profile_id, method)
       VALUES ($1, $2, $3)`,
      [postId, userId, method]
    );
  }

  async getPostStats(postId: string, days: number = 30) {
    const result = await db.query(`
      SELECT
        COUNT(DISTINCT pv.id) as views,
        COUNT(DISTINCT COALESCE(pv.user_profile_id::text, pv.session_id)) as unique_views,
        (SELECT COUNT(*) FROM reactions WHERE post_id = $1 AND created_at > NOW() - $2::interval) as reactions,
        (SELECT COUNT(*) FROM comments WHERE post_id = $1 AND created_at > NOW() - $2::interval) as comments,
        (SELECT COUNT(*) FROM shares WHERE post_id = $1 AND created_at > NOW() - $2::interval) as shares
      FROM post_views pv
      WHERE pv.post_id = $1 AND pv.created_at > NOW() - $2::interval
    `, [postId, `${days} days`]);

    return result.rows[0];
  }

  async getSummary(days: number = 30) {
    const result = await db.query(`
      SELECT
        (SELECT COUNT(*) FROM post_views WHERE created_at > NOW() - $1::interval) as total_views,
        (SELECT COUNT(DISTINCT COALESCE(user_profile_id::text, session_id)) FROM post_views WHERE created_at > NOW() - $1::interval) as unique_visitors,
        (SELECT COUNT(*) FROM reactions WHERE created_at > NOW() - $1::interval) as total_reactions,
        (SELECT COUNT(*) FROM comments WHERE created_at > NOW() - $1::interval) as total_comments,
        (SELECT COUNT(*) FROM shares WHERE created_at > NOW() - $1::interval) as total_shares
    `, [`${days} days`]);

    return result.rows[0];
  }

  async getTrending(days: number = 7, limit: number = 5) {
    const result = await db.query(`
      SELECT
        post_id,
        COUNT(DISTINCT pv.id) as views,
        (SELECT COUNT(*) FROM reactions r WHERE r.post_id = pv.post_id) as reactions,
        (SELECT COUNT(*) FROM comments c WHERE c.post_id = pv.post_id) as comments,
        (SELECT COUNT(*) FROM shares s WHERE s.post_id = pv.post_id) as shares
      FROM post_views pv
      WHERE pv.created_at > NOW() - $1::interval
      GROUP BY post_id
      ORDER BY (reactions + comments + shares) DESC
      LIMIT $2
    `, [`${days} days`, limit]);

    return result.rows;
  }
}
```

### Service Layer

```typescript
// analytics.service.ts
export class AnalyticsService {
  constructor(private repo: AnalyticsRepository) {}

  async trackView(postId: string, userId?: string, sessionId?: string) {
    await this.repo.recordView(postId, userId, sessionId);
  }

  async trackShare(postId: string, userId?: string, method?: string) {
    await this.repo.recordShare(postId, userId, method);
  }

  async getPostAnalytics(postId: string, period: string = '30d') {
    const days = this.parsePeriod(period);
    const stats = await this.repo.getPostStats(postId, days);

    return {
      post_id: postId,
      period,
      ...stats,
      engagement_rate: this.calcEngagement(stats),
    };
  }

  async getSummary(period: string = '30d') {
    const days = this.parsePeriod(period);
    return this.repo.getSummary(days);
  }

  async getTrending(period: string = '7d', limit: number = 5) {
    const days = this.parsePeriod(period);
    return this.repo.getTrending(days, limit);
  }

  private parsePeriod(period: string): number {
    const match = period.match(/^(\d+)d$/);
    return match ? parseInt(match[1]) : 30;
  }

  private calcEngagement(stats: any): number {
    const { views, reactions, comments, shares } = stats;
    if (views === 0) return 0;
    return ((reactions + comments + shares) / views) * 100;
  }
}
```

### Router Layer

```typescript
// analytics.router.ts
router.post('/views', async (req, res) => {
  const { post_id, session_id } = req.body;
  const userId = req.user?.id;  // From auth middleware, if available

  await analyticsService.trackView(post_id, userId, session_id);
  res.json({ success: true });
});

router.post('/shares', async (req, res) => {
  const { post_id, method } = req.body;
  const userId = req.user?.id;

  await analyticsService.trackShare(post_id, userId, method);
  res.json({ success: true });
});

router.get('/summary', async (req, res) => {
  const { period = '30d' } = req.query;
  const summary = await analyticsService.getSummary(period);
  res.json(summary);
});

router.get('/posts', async (req, res) => {
  const { period = '30d', limit = 10 } = req.query;
  const posts = await analyticsService.getAllPostsStats(period, limit);
  res.json({ period, posts });
});

router.get('/posts/:id', async (req, res) => {
  const { period = '30d' } = req.query;
  const stats = await analyticsService.getPostAnalytics(req.params.id, period);
  res.json(stats);
});

router.get('/trending', async (req, res) => {
  const { period = '7d', limit = 5 } = req.query;
  const posts = await analyticsService.getTrending(period, limit);
  res.json({ period, posts });
});
```

## Frontend Implementation

### View Tracking Hook

```typescript
// src/hooks/useTrackView.ts
'use client';

import { useEffect, useRef } from 'react';

export function useTrackView(postId: string) {
  const tracked = useRef(false);

  useEffect(() => {
    if (tracked.current) return;
    tracked.current = true;

    // Get or create session ID
    let sessionId = sessionStorage.getItem('analytics_session_id');
    if (!sessionId) {
      sessionId = crypto.randomUUID();
      sessionStorage.setItem('analytics_session_id', sessionId);
    }

    // Fire and forget
    fetch(`${process.env.NEXT_PUBLIC_API_URL}/api/analytics/views`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ post_id: postId, session_id: sessionId }),
    }).catch(() => {
      // Silent fail - don't break the page for analytics
    });
  }, [postId]);
}
```

### Share Tracking

```typescript
// src/lib/analytics.ts
export async function trackShare(postId: string, method: string) {
  try {
    await fetch(`${process.env.NEXT_PUBLIC_API_URL}/api/analytics/shares`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ post_id: postId, method }),
    });
  } catch {
    // Silent fail
  }
}
```

### Blog Post Integration

```typescript
// src/components/Templates/Post/PostTemplate.tsx
'use client';

import { useTrackView } from '@/hooks/useTrackView';

export function PostContent({ post }: { post: Post }) {
  useTrackView(post.databaseId.toString());

  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />

      <LikeButton postId={post.databaseId.toString()} />
      <ShareButton postId={post.databaseId.toString()} postTitle={post.title} />
      <CommentsSection postId={post.databaseId.toString()} />
    </article>
  );
}
```

### Share Button

```typescript
// src/components/blog/ShareButton.tsx
'use client';

import { trackShare } from '@/lib/analytics';

interface ShareButtonProps {
  postId: string;
  postTitle: string;
}

export function ShareButton({ postId, postTitle }: ShareButtonProps) {
  const handleShare = async () => {
    if (navigator.share) {
      // Native share
      trackShare(postId, 'native');
      await navigator.share({
        title: postTitle,
        url: window.location.href,
      });
    } else {
      // Fallback: copy link
      trackShare(postId, 'copy_link');
      await navigator.clipboard.writeText(window.location.href);
      // Show toast: "Link copied!"
    }
  };

  return <button onClick={handleShare}>Share</button>;
}
```

## Analytics Dashboard

### Dashboard Page

```typescript
// src/app/(application)/analytics/page.tsx
import { AnalyticsDashboard } from './components';

export default async function AnalyticsPage() {
  return (
    <div className="container py-8">
      <h1 className="text-2xl font-bold mb-6">Blog Analytics</h1>
      <AnalyticsDashboard />
    </div>
  );
}
```

### Dashboard Component

```typescript
// src/app/(application)/analytics/components/analytics-dashboard.tsx
'use client';

import { useState } from 'react';
import useSWR from 'swr';
import { StatsCards } from './stats-cards';
import { PostsTable } from './posts-table';
import { PeriodSelector } from './period-selector';

const fetcher = (url: string) => fetch(url).then(r => r.json());

export function AnalyticsDashboard() {
  const [period, setPeriod] = useState('30d');

  const { data: summary } = useSWR(
    `/api/analytics/summary?period=${period}`,
    fetcher
  );

  const { data: posts } = useSWR(
    `/api/analytics/posts?period=${period}&limit=10`,
    fetcher
  );

  return (
    <div className="space-y-6">
      <PeriodSelector value={period} onChange={setPeriod} />

      {summary && <StatsCards data={summary} />}

      {posts && <PostsTable posts={posts.posts} />}
    </div>
  );
}
```

### Stats Cards

```typescript
// src/app/(application)/analytics/components/stats-cards.tsx
interface StatsCardsProps {
  data: {
    total_views: number;
    total_reactions: number;
    total_comments: number;
    total_shares: number;
  };
}

export function StatsCards({ data }: StatsCardsProps) {
  const cards = [
    { label: 'Views', value: data.total_views },
    { label: 'Reactions', value: data.total_reactions },
    { label: 'Comments', value: data.total_comments },
    { label: 'Shares', value: data.total_shares },
  ];

  return (
    <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
      {cards.map(card => (
        <div key={card.label} className="bg-card p-4 rounded-lg border">
          <div className="text-sm text-muted-foreground">{card.label}</div>
          <div className="text-2xl font-bold">{card.value.toLocaleString()}</div>
        </div>
      ))}
    </div>
  );
}
```

### Posts Table

```typescript
// src/app/(application)/analytics/components/posts-table.tsx
interface Post {
  post_id: string;
  title?: string;
  views: number;
  reactions: number;
  comments: number;
  shares: number;
  engagement_rate: number;
}

export function PostsTable({ posts }: { posts: Post[] }) {
  return (
    <div className="border rounded-lg overflow-hidden">
      <table className="w-full">
        <thead className="bg-muted">
          <tr>
            <th className="text-left p-3">Post</th>
            <th className="text-right p-3">Views</th>
            <th className="text-right p-3">Reactions</th>
            <th className="text-right p-3">Comments</th>
            <th className="text-right p-3">Shares</th>
            <th className="text-right p-3">Engagement</th>
          </tr>
        </thead>
        <tbody>
          {posts.map(post => (
            <tr key={post.post_id} className="border-t">
              <td className="p-3">{post.title || post.post_id}</td>
              <td className="text-right p-3">{post.views.toLocaleString()}</td>
              <td className="text-right p-3">{post.reactions}</td>
              <td className="text-right p-3">{post.comments}</td>
              <td className="text-right p-3">{post.shares}</td>
              <td className="text-right p-3">{post.engagement_rate.toFixed(1)}%</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```

## Dashboard UI Mockup

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Blog Analytics                                    Last 30 days  ▼      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐   │
│  │    Views     │ │  Reactions   │ │   Comments   │ │    Shares    │   │
│  │    8,203     │ │     847      │ │     193      │ │     284      │   │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘   │
│                                                                         │
│  Top Posts                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Post                      Views  Reactions  Comments  Shares  % │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ Skincare Routine 101      2,341       127        34      52  9.1│   │
│  │ Winter Skin Tips          1,876        98        28      41  8.9│   │
│  │ Acne Myths Debunked       1,243       112        42      38 15.4│   │
│  │ SPF Guide                 1,102        84        19      29 12.0│   │
│  │ Retinol for Beginners       987       156        31      44 23.4│   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Scope Summary

### Backend

| Layer | Task | Scope |
|-------|------|-------|
| Schema | `post_views` table | Small |
| Schema | `shares` table | Small |
| Repo | Views repository | Small |
| Repo | Shares repository | Small |
| Repo | Analytics aggregation queries | Medium |
| Service | Analytics service | Medium |
| Router | Tracking endpoints (2) | Small |
| Router | Aggregation endpoints (4) | Small |
| Tests | Unit tests | Medium |

### Frontend

| Component | Purpose | Scope |
|-----------|---------|-------|
| `useTrackView` hook | Track post views | Small |
| `trackShare` util | Track share clicks | Small |
| Analytics dashboard page | `/analytics` route | Small |
| `StatsCards` | Summary cards | Small |
| `PostsTable` | Top posts table | Small |
| `PeriodSelector` | 7d/30d/90d toggle | Small |
| Charts (optional) | Trend visualizations | Medium |

## Comparison: GA4 vs In-House

| Aspect | GA4 | In-House |
|--------|-----|----------|
| Cost | Free (with limits) | Your infrastructure |
| Setup effort | Small | Medium-Large |
| Data ownership | Google | You |
| Custom queries | Limited | Full SQL |
| Real-time | Built-in | Build it yourself |
| Data retention | 14 months | Unlimited |
| User-level data | Limited | Full control |
| In-app dashboard | No (separate GA UI) | Yes |
| Third-party dependency | Yes | No |
| Sampling | Yes (high traffic) | No |

## When to Choose In-House

- You want analytics in your app (not separate GA dashboard)
- You need user-level tracking tied to your profiles
- You want full SQL access for custom queries
- You need data retention beyond 14 months
- You want to avoid third-party dependencies
- You need precise data without sampling
