# Literal JSON-LD breadcrumb leaf audit

A page title and a breadcrumb label can drift independently. This dependency-free Python example inspects literal JSON-LD BreadcrumbList data in public HTML. It checks one explicit leaf name and destination; it does not decide whether a page should rank or whether a search engine will display a breadcrumb.

I am Leon Reed, maker of MyAIRap.video. AI assisted with this original code and documentation. Ten synthetic cases were executed locally. This is a standalone teaching utility, not private application source or a deployment script. It does not send index submissions or change a website.

## Run the complete utility

Save the following as breadcrumb_audit.py. Run `python breadcrumb_audit.py` for the offline fixtures. Expected output: `10 synthetic breadcrumb checks passed`. Optionally pass a public URL and the expected final breadcrumb name as two arguments. That optional command makes one ordinary public GET and reports issues as JSON.

```python
"""Inspect literal JSON-LD breadcrumb leaves; no browser or search-engine claims."""
import json
from html.parser import HTMLParser
from urllib.request import urlopen

class Scripts(HTMLParser):
    def __init__(self):
        super().__init__(); self.active=False; self.parts=[]; self.scripts=[]
    def handle_starttag(self, tag, attrs):
        if tag == 'script':
            self.active=dict(attrs).get('type','').lower() == 'application/ld+json'
            self.parts=[]
    def handle_data(self, text):
        if self.active: self.parts.append(text)
    def handle_endtag(self, tag):
        if tag == 'script' and self.active:
            self.scripts.append(''.join(self.parts)); self.active=False

def nodes(value):
    if isinstance(value,list):
        for child in value: yield from nodes(child)
    elif isinstance(value,dict):
        yield value
        if '@graph' in value: yield from nodes(value['@graph'])

def audit(html, expected_url, expected_name):
    parser=Scripts(); parser.feed(html)
    found=[]; issues=[]
    for text in parser.scripts:
        try: value=json.loads(text)
        except ValueError:
            issues.append('invalid_json'); continue
        for node in nodes(value):
            kinds=node.get('@type',[])
            if isinstance(kinds,str): kinds=[kinds]
            if 'BreadcrumbList' in kinds: found.append(node)
    if len(found) != 1: return issues+['breadcrumb_count:'+str(len(found))]
    items=found[0].get('itemListElement',[])
    if not items or not all(isinstance(x,dict) and type(x.get('position')) is int for x in items):
        return issues+['invalid_items']
    positions=[x['position'] for x in items]
    if sorted(positions) != list(range(1,len(items)+1)):
        return issues+['invalid_positions']
    leaf=max(items,key=lambda x:x['position']); item=leaf.get('item')
    url=item.get('@id',item.get('url','')) if isinstance(item,dict) else item
    name=leaf.get('name',item.get('name') if isinstance(item,dict) else None)
    if not isinstance(url,str) or url.rstrip('/') != expected_url.rstrip('/'):
        issues.append('destination_mismatch')
    if name != expected_name: issues.append('label_mismatch')
    return issues

def fixtures():
    url='https://example.com/remix'; name='Rap Generator'
    leaf={'position':2,'name':name,'item':url}
    def trail(last=leaf):return {'@type':'BreadcrumbList','itemListElement':[{'position':1,'name':'Home','item':'https://example.com/'},last]}
    def html(value):return '<script type="application/ld+json">'+json.dumps(value)+'</script>'
    cases=[(html(trail()),[]),
           (html(trail({**leaf,'name':'Old label'})),['label_mismatch']),
           (html(trail({**leaf,'item':'https://example.com/other'})),['destination_mismatch']),
           (html({'@type':'WebPage'}),['breadcrumb_count:0']),
           (html([trail(),trail()]),['breadcrumb_count:2']),
           (html({'@graph':[{'@type':'WebPage'},trail()]}),[]),
           (html({**trail(),'@type':['Thing','BreadcrumbList']}),[]),
           (html(trail({'position':2,'item':{'@id':url,'name':name}})),[]),
           (html(trail({**leaf,'position':True})),['invalid_items']),
           (html(trail({**leaf,'position':1})),['invalid_positions'])]
    for source, expected in cases: assert audit(source,url,name)==expected
    print('10 synthetic breadcrumb checks passed')

if __name__ == '__main__':
    import sys
    if len(sys.argv)==1: fixtures()
    elif len(sys.argv)==3:
        with urlopen(sys.argv[1],timeout=20) as response:
            source=response.read().decode('utf-8')
        print(json.dumps({'url':sys.argv[1],'expectedName':sys.argv[2],'issues':audit(source,sys.argv[1],sys.argv[2])}))
    else: raise SystemExit('Usage: breadcrumb_audit.py [PUBLIC_URL EXPECTED_LEAF_NAME]')
```

## What the contract checks

The parser reads application/ld+json script contents and walks top-level objects, arrays and @graph collections. Exactly one BreadcrumbList is required by this deliberately narrow contract. Items must have integer positions forming a contiguous sequence starting at one; booleans are rejected even though Python considers them integers. The final position determines the leaf, so JSON array order alone does not choose it.

The destination comparison permits a trailing slash difference, but it does not silently drop query parameters, change hosts or rewrite schemes. The expected label is supplied explicitly. A full page title can contain a brand suffix or more context than the intended breadcrumb label, so blindly copying the entire title is not the check this utility makes.

The fixtures cover a correct trail, an old label, another destination, missing and duplicate trails, @graph, a list-valued type, an object-valued item, a boolean position and duplicated positions. A clean result means those structural and literal expectations held. It is not a complete schema validator or an accessibility test.

## Keep the evidence layers separate

This script reads the initial HTTP HTML. It does not execute client JavaScript. If your application changes structured data after hydration, inspect that rendered version separately. A passing raw response does not prove the client agrees, and a passing browser view does not prove a crawler received the same initial response.

The parser intentionally does not fetch remote JSON-LD contexts or expand semantic aliases. It expects the documented shapes rather than arbitrary graph vocabularies. Treat parse failures as observations to review; do not automatically rewrite a live page based on them.

The [photo-based Rap Generator guide](https://myairap.video/rap-style-remix) is our maker-owned product context for checking several page labels independently. This utility can be used without the product. There is no claim that passing these fixtures establishes indexing, rich-result eligibility or creative performance quality.
