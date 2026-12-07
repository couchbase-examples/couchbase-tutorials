---
path: "/tutorial-filter-media-renditions-with-couchbase-sqlpp"
title: Filter media renditions with Couchbase SQL++ array indexes
short_title: Filter Media Renditions with SQL++
description:
  - Use a single ANY predicate to match two fields on the same array element.
  - Index the height of video renditions and verify the query plan with EXPLAIN.
content_type: tutorial
filter: query
technology:
  - server
  - query
  - index
tags:
  - SQL++ (N1QL)
  - Data Modeling
  - Query Workbench
sdk_language:
  - any
length: 10 Mins
---

<!-- [abstract] -->

## Introduction

A review queue needs to find posts that have a video at least 720 pixels tall. One image and one small video can make a post look eligible when the query checks the type and height separately. In Couchbase, a single `ANY` expression binds both conditions to the same array element. This tutorial reproduces the false positive and then checks the plan for a matching array index.

I work on EasyDown, whose [video downloader API documentation](https://easydown.org/docs/en/api) describes a normalized response with separate video, image, and audio arrays. In this example, an ingestion worker has already mapped the response into application-owned `media` records. The fixture uses invented IDs and keeps only media type and dimensions. You can run the entire tutorial with a local database and no upstream calls.

## Prerequisites

Use a Couchbase Server 7.6 cluster with the Data, Index, and Query services enabled. Create a new bucket named `media_lab` with the default scope and collection. Run the examples in Query Workbench with the query context unset.

## Load four review records

Use `UPSERT` so you can rerun the fixture. The `mixed` document holds a tall image beside a small video. The `unknown-height` document represents a video for which the ingestion worker could not determine the dimensions.

```sql
UPSERT INTO media_lab (KEY, VALUE) VALUES
  ("mixed", {"media": [{"kind": "image", "height": 1600},
                       {"kind": "video", "height": 360}]}),
  ("ready", {"media": [{"kind": "video", "height": 720},
                       {"kind": "video", "height": 1080}]}),
  ("unknown-height", {"media": [{"kind": "video"}]}),
  ("empty", {"media": []});
```

Create the index and wait for it to show **online** in the Indexes page. In Query Workbench, select `request_plus` scan consistency for the fixture queries if you run them immediately after inserting the documents.

```sql
CREATE INDEX ix_video_height ON media_lab (
  DISTINCT ARRAY m.height FOR m IN media WHEN m.kind = "video" END
);
```

## Reproduce the false positive

`USE KEYS` limits this demonstration to the four fixture documents. Each `ANY` can succeed on a different element, so the tall image makes `mixed` pass the height check.

```sql
SELECT RAW META(p).id
FROM media_lab AS p USE KEYS ["mixed", "ready", "unknown-height", "empty"]
WHERE (ANY m IN p.media SATISFIES m.kind = "video" END)
  AND (ANY m IN p.media SATISFIES m.height >= 720 END)
ORDER BY META(p).id;
```

Expected result: `["mixed", "ready"]`.

## Require both fields on the same rendition

Keep both conditions inside one `SATISFIES` clause. The 720-pixel boundary is inclusive. An unknown height and an empty media array both fall outside the eligible set. `ANY` returns a matching document once even if it contains several eligible renditions.

```sql
SELECT RAW META(p).id
FROM media_lab AS p
WHERE ANY m IN p.media
      SATISFIES m.kind = "video" AND m.height >= 720 END
ORDER BY META(p).id;
```

Expected result: `["ready"]`.

## Check the access path

In Query Workbench, click **Explain** on the corrected query. Find the `IndexScan3` operator and check its `index` value is `ix_video_height`. Expand `spans` to see the inclusive lower bound of `720`. The index expression's `WHEN` clause admits only videos, so even a tall image contributes no height key to this index. The plan can still include a filter or fetch to finish evaluating the query.

Use the same pattern for other requirements on one item, such as a specific audio codec and a minimum bit rate. If your UI needs one row per matching rendition, use `UNNEST` with both conditions on the same unnest alias and evaluate that query's plan separately.

## Clean up

Delete the `media_lab` bucket after trying the example if you created it solely for this tutorial.
