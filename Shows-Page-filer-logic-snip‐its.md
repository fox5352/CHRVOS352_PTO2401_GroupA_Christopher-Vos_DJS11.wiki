## We break the data management into a few stages. First, we initialize the variables:

```typescript
function Shows() {
  // Pagination and filtering state
  const [searchParams] = useSearchParams()
  const currentPage = Number(searchParams.get('page') || 0)
  const selectedGenre = searchParams.get('q') || '*'
  const titleQuery = searchParams.get('title') || '*'
  
  // Page ordering
  const order = searchParams.get('order') || 'a-z'
  
  // Page data
  const [previewCards, setPreviewCards] = useState<Preview[] | null>()

```

## Next, we fetch the data needed for the page and set the page state accordingly:

```typescript
interface GenreTag { // Defined at the top of the file
  title: string
  id: number
}

/**
 * Fetches available genres from the database
 */
useEffect(() => {
  const fetchGenre = async () => {
    const data: GenreTag[] = (await getAllGenres()).map((genre) => ({
      title: genre.title,
      id: genre.id,
    }))
    setAvailableGenres(data)
  }
  fetchGenre()
}, [])

/**
 * Fetches preview cards and memoizes it
 */
const fetchPreviewCards = useMemo(async () => {
  setIsLoading(true)
  const previewData = await getPreview()
  
  if (previewData == null) {
    setError({
      message: 'Failed to fetch preview cards',
      color: 'text-rose-500',
    })
    setIsLoading(false)
    return
  }

  setIsLoading(false)
  return previewData
}, [])

/**
 * Fetches memoized data and sets it as page data
 */
useEffect(() => {
  const func = async () => {
    setIsLoading(true)
    setError(null)

    const previewData = await fetchPreviewCards

    if (!previewData) {
      setError({
        message: 'Failed to fetch preview cards',
        color: 'text-rose-500',
      })
      setIsLoading(false)
      return
    }

    setPreviewCards(previewData)
    setIsLoading(false)
  }
  func()
}, [fetchPreviewCards])
```

## After that comes the fun part, where filtering comes in. We have two functions:

```typescript
const getFilteredPreviewsByGenre = async (): Promise<Preview[] | undefined> => {
  const previewData = await fetchPreviewCards
  if (!previewData) return undefined

  // Return all previews if no genre filter is applied
  if (selectedGenre === '*') {
    return previewData
  }

  // Return undefined if no genres are available
  if (!availableGenres) return

  const selectedGenreData = availableGenres.find(
    (genre) => genre.title === selectedGenre
  )

  if (!selectedGenreData) return

  return previewData.filter((preview) =>
    preview.genres.includes(selectedGenreData.id)
  )
}

const filterPreviews = (previews: Preview[]): Preview[] => {
  if (titleQuery === '*') {
    return previews
  }

  const normalizedQuery = titleQuery.toLowerCase()

  const fuseInit = new Fuse(previews, {
    keys: ['title', 'description'],
    threshold: 0.3,
  })

  const result = fuseInit.search(normalizedQuery)

  return result.map((res) => res.item)
}
```

## These functions are utilized in a `useEffect` to apply filtering:

```typescript
const filterPreviewData = useCallback(async () => {
  // Apply filters sequentially
  const genreFilteredPreviews = await getFilteredPreviewsByGenre()
  if (!genreFilteredPreviews) return

  const filteredPreviews = filterPreviews(genreFilteredPreviews)
  setPreviewCards(filteredPreviews)
}, [selectedGenre, availableGenres, titleQuery, fetchPreviewCards])

useEffect(() => {
  filterPreviewData()
}, [filterPreviewData])
```
## Now we need to aply the order funcnality

```typescript
const filterOrder = (order: string, preview: Preview[]): Preview[] => {
  const sortedPreviews = [...preview] // Create a copy to avoid mutating the original array

  switch (order) {
    case 'a-z':
      // Sort alphabetically by title in ascending order (A-Z)
      return sortedPreviews.sort((a, b) => a.title.localeCompare(b.title))

    case 'z-a':
      // Sort alphabetically by title in descending order (Z-A)
      return sortedPreviews.sort((a, b) => b.title.localeCompare(a.title))

    case 'asc':
      // Sort by 'updated' date in ascending order (oldest to newest)
      return sortedPreviews.sort(
        (a, b) => new Date(a.updated).getTime() - new Date(b.updated).getTime()
      )

    case 'dsc':
      // Sort by 'updated' date in descending order (newest to oldest)
      return sortedPreviews.sort(
        (a, b) => new Date(b.updated).getTime() - new Date(a.updated).getTime()
      )

    default:
      // Return the original order if no valid sorting order is specified
      return sortedPreviews
  }
}

useEffect(() => {
  if (!previewCards) return
  setPreviewCards(filterOrder(order, previewCards))
}, [order])
```

## I also aply the `filterOrder` function on the mapping funcoin on the inital load to

```typescript
/**
 * Returns a slice of preview cards for the current page
 */
const getCurrentPageCards = () => {
  if (previewCards) {
    const startIndex = currentPage * ITEMS_PER_PAGE
    const endIndex = Math.min(
      startIndex + ITEMS_PER_PAGE,
      previewCards.length
    )
    return filterOrder(order, previewCards)
      .slice(startIndex, endIndex)
      .map((preview) => <Card key={Number(preview.id)} {...preview} />)
  }
}
```

## Then comes the page render states

```typescript
// ----------------------------------------------- page states -----------------------------------------------
if (error) {
  return (
    <ErrorMessage
      className={error.color}
      message={error.message}
      size="text-3xl"
    />
  )
}

if (isLoading) {
  return (
    <div className="w-screen h-screen flex justify-center items-center overflow-hidden">
      <Loading className="text-7xl h-full w-1/2 max-w-xs" />
    </div>
  )
}

return (
  <div className="flex flex-col w-full justify-center items-center">
    <SearchBar />
    <PreviewFilterBar genres={availableGenres || []} />
    <div className="w-full flex flex-wrap justify-evenly gap-4 overflow-auto p-1">
      {previewCards && getCurrentPageCards()}
    </div>
    <PageNavButtons currentPage={currentPage} />
  </div>
)
```



----
# [Next](Shows-id)