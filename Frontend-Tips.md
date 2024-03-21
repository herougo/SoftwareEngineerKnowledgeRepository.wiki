1) Use HSL instead of RGB for colours (e.g. easier to see changes such as lightness differences)
2) Avoid Viewport units (i.e. 100vw, 100vh) because

    - they do not account for scroll bars
    - they do not account for address bars on mobile
    - zooms don't work

3) Avoid position absolute unless necessary (e.g. flex and grid not working)

Sources:

1) https://www.youtube.com/watch?v=EJtmfkKulNA
2) https://www.youtube.com/watch?v=veEqYQlfNx8
3) https://www.youtube.com/watch?v=fF_NVrd1s14