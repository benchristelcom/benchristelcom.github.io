# How to Verify Ownership of a Domain for GitLab Pages using Namecheap

Before GitLab will let you use a custom domain for your GitLab Pages site,
it requires you to verify ownership of the domain. The way you verify ownership
is by creating a TXT DNS record with a verification code chosen by GitLab.
This proves to GitLab that you control the DNS records.

The process for creating this TXT record on Namecheap.com is unfortunately not
obvious. For example, when I tried to verify my domain `search.waywardweb.org`,
here is what GitLab told me to put in the TXT record:

```
_gitlab-pages-verification-code.search.waywardweb.org TXT gitlab-pages-verification-code=ef98XXXXXXXXXXXXXXXXXXXXXXXX115a
```

When I pasted this into Namecheap, GitLab wasn't able to verify the domain.

What I eventually figured out is that Namecheap tries to be helpful by appending
my apex domain, `waywardweb.org` to the domain name of this TXT record. So
what I had to do was:

1. Navigate to "Domain List" in the Namecheap sidebar
2. Find my apex domain, `waywardweb.org`, in the list, and click on it.
3. Click "Advanced DNS".
4. Click "Add new record".
5. Select "TXT Record" as the record type.
6. In the "Host" field, paste in `_gitlab-pages-verification-code.search` to
   verify the `search.waywardweb.org` subdomain. NOTE: `waywardweb.org` does
   not appear in the Host field!
7. In the "Value" field, paste in
   `gitlab-pages-verification-code=ef98XXXXXXXXXXXXXXXXXXXXXXXX115a` (the code
   provided by GitLab).
8. Click the checkmark to save.
