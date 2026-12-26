# Random meme web page in Go

A web server with one job: every time you refresh the page, you get another meme.

It asks [meme-api.com](https://github.com/D3vd/Meme_Api) for a random post from three subreddits, reads the JSON into a struct, and writes a small HTML page. Only the Go standard library is used.

```bash
go run main.go
```

## What it teaches

- Calling a JSON API with `http.Get`
- Mapping JSON to a struct with tags such as `json:"postLink"`
- Serving a page with `http.HandleFunc`

**Try next:** use `html/template` instead of joining strings. It escapes the title, so a strange post cannot break the page.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
