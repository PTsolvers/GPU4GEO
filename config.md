+++

# No `prepath` here: it would override the prefix set by the build action
# (empty for the live site, previews/PR<N> for PR previews).

ignore = ["website-memo.md", "_pubbot/"]

# Layout information

author = "GPU4GEO"
author_blurb = "Frontier GPU multi-physics solvers"
author_short = "GPU4GEO"

meta_descr = "GPU4GEO project website"
meta_kw = "GPU,Earth-sciences,Supercomputing"

tw_card = "summary"
tw_title = author_short
tw_descr = meta_descr

website_url = "https://gpu4geo.org"

footer_notice = """
  © $(Dates.year(Dates.now())) $author · Powered by
    <a href="https://franklin.jl">Franklin.jl</a> &
    <a href="https://github.com/luizdepra/hugo-coder/">Coder</a>."""

nav_items = [
  "About" => "/about/",
  "∂GPU4GEO" => "/dgpu4geo/",
  "News"  => "/posts/",
  "Videos" => "/videos/",
  "Team" => "/team/",
  "Software" => "/software/",
  "Publications" => "/publications/"
]

# Social URLs for the home page

social_github   = "https://github.com/PTsolvers/"
social_youtube  = "https://www.youtube.com/@gpu4geo"

# Layout / Franklin specifics

content_tag = ""
heading_link = false
heading_post = """
  <a class="heading-link" href="#HEADING_ID">
    <i class="fa fa-link" aria-hidden="true"></i>
  </a>
  """
fn_title = ""
+++

\newcommand{\html}[1]{~~~#1~~~}
