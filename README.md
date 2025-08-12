# Ash `aggregate` for `has_many` with `no_attributes?: true` bug

## Symptoms
Post has a has_many relationship called important_tags with no_attributes? true, but the count aggregate for this fails.

```elixir
relationships do
  has_many :important_tags, MyDomain.Tag do
    public? true
    no_attributes? true
    filter expr(posts.id == parent(id) and importance > 5)
    sort importance: :desc
  end
end

aggregates do
  count :important_tags_count, :important_tags
end
```

## Reproduction Method

### Failing Test
```shell
$ MIX_ENV=test mix ecto.reset
$ mix test test/my_domain/post_test.exs:113
```

This will result in the following error: 


```
  1) test tags aggregates for has_many with no_attributes? true (MyDomain.PostTest)
     test/my_domain/post_test.exs:108
     ** (Ash.Error.Unknown) 
     Bread Crumbs:
       > Error returned from: MyDomain.Post.read

     Unknown Error

     * ** (Postgrex.Error) ERROR 42803 (grouping_error) column "st0.id" must appear in the GROUP BY clause or be used in an aggregate function

         query: SELECT p0."id", coalesce(s1."important_tags_count"::bigint, $1::bigint)::bigint FROM "posts" AS p0 LEFT OUTER JOIN LATERAL (SELECT DISTINCT ON (st0."id") coalesce(count(*), $2::bigint)::bigint AS "important_tags_count" FROM "public"."tags" AS st0 INNER JOIN "public"."post_tags" AS sp1 ON st0."id" = sp1."tag_id" INNER JOIN "public"."posts" AS sp2 ON sp2."id" = sp1."post_id" WHERE (sp2."id"::bigint = p0."id"::bigint::bigint) AND (st0."importance"::bigint > $3::bigint)) AS s1 ON TRUE WHERE (p0."id"::bigint = $4::bigint)
```
