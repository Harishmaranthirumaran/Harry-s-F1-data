# Supabase RLS Security Fix - Harry's F1 Project

## Overview
Fixed critical Row Level Security (RLS) vulnerabilities in the Harry's F1 Supabase project that were exposing sensitive data through the public API.

## Issue
Supabase Security Advisor flagged: **"Sensitive data publicly accessible"**

### Root Cause
- Multiple tables in the `public` schema had RLS disabled
- The `user_profiles` table contains email addresses and was publicly accessible
- Anyone with the project URL could read all rows including sensitive user data

## Tables Affected
| Table | Risk Level | Contains |
|-------|------------|----------|
| `user_profiles` | **CRITICAL** | Email, full_name, user IDs |
| `driver_constants` | Medium | F1 driver data |
| `sessions` | Low | Race session data |
| `lap_history` | Low | Historical lap times |
| `position_history` | Low | Historical positions |
| `f1_knowledge` | Low | Knowledge base content |
| `telemetry_cache` | Medium | Internal telemetry cache |

## Solution Applied

### 1. Enabled RLS on All Tables
```sql
ALTER TABLE user_profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE driver_constants ENABLE ROW LEVEL SECURITY;
ALTER TABLE sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE lap_history ENABLE ROW LEVEL SECURITY;
ALTER TABLE position_history ENABLE ROW LEVEL SECURITY;
ALTER TABLE f1_knowledge ENABLE ROW LEVEL SECURITY;
ALTER TABLE telemetry_cache ENABLE ROW LEVEL SECURITY;
```

### 2. Created Security Policies

#### user_profiles (Sensitive - User Data)
```sql
-- Users can only read/write their own profile
CREATE POLICY "Users can read own profile"
ON user_profiles FOR SELECT
TO authenticated
USING (id = auth.uid());

CREATE POLICY "Users can update own profile"
ON user_profiles FOR UPDATE
TO authenticated
USING (id = auth.uid())
WITH CHECK (id = auth.uid());

-- Anon users denied access
REVOKE ALL ON user_profiles FROM anon;
GRANT SELECT, UPDATE ON user_profiles TO authenticated;
```

#### driver_constants, sessions, lap_history, position_history, f1_knowledge (Public F1 Data)
```sql
-- Public read access for F1 data
CREATE POLICY "Public read access"
ON driver_constants FOR SELECT
TO anon, authenticated
USING (true);

CREATE POLICY "Authenticated can write"
ON driver_constants FOR ALL
TO authenticated
USING (true)
WITH CHECK (true);
```

#### telemetry_cache (Internal Cache)
```sql
-- Deny anon, allow authenticated
CREATE POLICY "Authenticated only"
ON telemetry_cache FOR ALL
TO authenticated
USING (true)
WITH CHECK (true);

REVOKE ALL ON telemetry_cache FROM anon;
```

### 3. Revoked Public (Anonymous) Access
```sql
-- Remove anon access from sensitive tables
REVOKE ALL ON user_profiles FROM anon;
REVOKE ALL ON telemetry_cache FROM anon;

-- Grant minimal anon access for public F1 data
GRANT SELECT ON driver_constants TO anon;
GRANT SELECT ON sessions TO anon;
GRANT SELECT ON lap_history TO anon;
GRANT SELECT ON position_history TO anon;
GRANT SELECT ON f1_knowledge TO anon;
```

## Final Security Model

| Table | RLS Enabled | Anon Access | Authenticated Access |
|-------|-------------|-------------|---------------------|
| user_profiles | ✅ | **DENIED** | Own profile only |
| driver_constants | ✅ | READ | READ/WRITE |
| sessions | ✅ | READ | READ/WRITE |
| lap_history | ✅ | READ | READ/WRITE |
| position_history | ✅ | READ | READ/WRITE |
| f1_knowledge | ✅ | READ | READ/WRITE |
| telemetry_cache | ✅ | **DENIED** | READ/WRITE |

## Verification
```bash
# Test anon access (should fail for user_profiles)
curl -s "https://yxttfdwgqrqshkovbhsh.supabase.co/rest/v1/user_profiles" \
  -H "apikey: YOUR_ANON_KEY" \
  -H "Authorization: Bearer YOUR_ANON_KEY"
# Expected: {"message":"Permission denied"} or empty array

# Test public read (should work for driver_constants)
curl -s "https://yxttfdwgqrqshkovbhsh.supabase.co/rest/v1/driver_constants" \
  -H "apikey: YOUR_ANON_KEY"
# Expected: Array of driver data
```

## Lessons Learned

1. **Always enable RLS on tables with sensitive data** - Even if you don't think the API is public
2. **Supabase exposes all tables in the public schema by default** - Be intentional about what's public
3. **Use `auth.uid()` for user-scoped policies** - Prevents users from accessing each other's data
4. **Revoke anon access proactively** - Don't rely on "no one knows the URL" security
5. **Service role key bypasses RLS** - Only use for admin operations, never expose to frontend

## References
- [Supabase RLS Documentation](https://supabase.com/docs/guides/auth/row-level-security)
- [PostgreSQL RLS Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [Supabase Security Best Practices](https://supabase.com/docs/guides/platform/security)

---
**Date**: 2026-07-29  
**Project**: Harry's F1 (yxttfdwgqrqshkovbhsh)  
**Severity**: Critical - Fixed ✅
