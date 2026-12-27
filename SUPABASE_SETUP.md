# Firefly Jar accounts setup (free, 5 minutes)

GitHub Pages only hosts static files, so accounts and private jars live in
Supabase (free tier: auth + Postgres database).

1. Go to supabase.com, sign up (GitHub login works), create a project
   named `firefly-jar`. Pick a strong database password and save it.
2. In the project: SQL Editor, paste and run:

```sql
create table public.entries (
  id text primary key,
  user_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  note text default '',
  category text default 'Life',
  minutes int default 30,
  date date not null
);
alter table public.entries enable row level security;
create policy "own entries select" on public.entries
  for select using (auth.uid() = user_id);
create policy "own entries insert" on public.entries
  for insert with check (auth.uid() = user_id);
create policy "own entries update" on public.entries
  for update using (auth.uid() = user_id);
create policy "own entries delete" on public.entries
  for delete using (auth.uid() = user_id);
```

3. Project Settings, API: copy the Project URL and the `anon public` key.
   The anon key is safe to publish; row-level security above is what keeps
   every person's jar private.
4. Put those two values in `index.html` (SUPABASE_URL, SUPABASE_ANON_KEY),
   or give them to Muse and it will wire and deploy it.
5. Authentication, URL Configuration: set Site URL to
   https://fatemehkhosravi002.github.io/firefly-jar/
