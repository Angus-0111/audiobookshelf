<template>
  <modals-modal v-model="show" name="collections" :processing="processing" :width="500" :height="'unset'">
    <template #outer>
      <div class="absolute top-0 left-0 p-5 w-2/3 overflow-hidden pointer-events-none">
        <p class="text-3xl text-white truncate">{{ title }}</p>
      </div>
    </template>

    <div ref="container" class="w-full rounded-lg bg-bg box-shadow-md overflow-y-auto overflow-x-hidden" style="max-height: 80vh">
      <div v-if="show" class="w-full h-full">
        <div class="py-4 px-4">
          <h1 v-if="!showBatchCollectionModal" class="text-2xl">{{ $strings.LabelAddToCollection }}</h1>
          <h1 v-else class="text-2xl">{{ $getString('LabelAddToCollectionBatch', [selectedBookIds.length]) }}</h1>
        </div>
        <div class="w-full overflow-y-auto overflow-x-hidden max-h-96">
          <transition-group name="list-complete" tag="div">
            <modals-collections-collection-item v-for="collection in sortedCollections" :key="collection.id" :collection="collection" :book-cover-aspect-ratio="bookCoverAspectRatio" class="list-complete-item" @add="addToCollection" @remove="removeFromCollection" @close="show = false" />
          </transition-group>
        </div>
        <div v-if="!collections.length" class="flex h-32 items-center justify-center text-center px-2">
          <div>
            <p class="text-xl mb-2">{{ $strings.MessageNoCollections }}</p>
            <div class="text-sm flex items-center justify-center text-gray-200">
              <p>{{ $strings.MessageBookshelfNoCollectionsHelp }}</p>
              <ui-tooltip :text="$strings.LabelClickForMoreInfo" class="inline-flex ml-2">
                <a href="https://www.audiobookshelf.org/guides/collections" target="_blank" class="inline-flex">
                  <span class="material-symbols text-xl w-5 text-gray-200">help_outline</span>
                </a>
              </ui-tooltip>
            </div>
          </div>
        </div>

        <!-- Inline picker when no pre-selection exists -->
        <div v-if="!selectedLibraryItemId && !selectedBookIds.length" class="px-4 pb-2 text-gray-200">
          <p class="mb-2 text-center">{{ $strings.MessageSelectBooksToCreateCollection || 'Select books to create a collection.' }}</p>
          <div class="w-full max-h-64 overflow-y-auto rounded border border-white/10">
            <div v-if="inlinePickerLoading" class="flex items-center justify-center py-6">
              <ui-loading-indicator />
            </div>
            <template v-else>
              <div v-for="item in inlineItems" :key="item.id" class="flex items-center px-3 py-2 hover:bg-white/5">
                <input :id="'pick-' + item.id" v-model="selectedInlineBookIds" type="checkbox" class="mr-3" :value="item.id" />
                <label :for="'pick-' + item.id" class="truncate cursor-pointer">{{ item.media?.metadata?.title || item.title }}</label>
              </div>
              <div v-if="!inlineItems.length" class="text-center py-4 text-gray-300">{{ $strings.MessageNoResults || 'No results' }}</div>
            </template>
          </div>
        </div>

        <div class="w-full h-px bg-white/10" />
        <form @submit.prevent="submitCreateCollection">
          <div class="flex px-4 py-2 items-center text-center border-b border-white/10 text-white/80">
            <div class="grow px-2">
              <ui-text-input v-model="newCollectionName" :placeholder="$strings.PlaceholderNewCollection" class="w-full" />
            </div>
            <ui-btn type="submit" color="bg-success" :disabled="!canSubmit" :padding-x="4" class="h-10">{{ $strings.ButtonCreate }}</ui-btn>
          </div>
        </form>
      </div>
    </div>
  </modals-modal>
</template>

<script>
export default {
  data() {
    return {
      newCollectionName: '',
      processing: false,
      inlinePickerLoading: false,
      inlineItems: [],
      selectedInlineBookIds: []
    }
  },
  watch: {
    show(newVal) {
      if (newVal) {
        this.loadCollections()
        this.newCollectionName = ''
        if (!this.selectedLibraryItemId && !this.selectedBookIds.length) {
          this.loadInlineItems()
        }
      } else {
        this.$store.commit('setSelectedLibraryItem', null)
      }
    }
  },
  computed: {
    show: {
      get() {
        return this.$store.state.globals.showCollectionsModal
      },
      set(val) {
        this.$store.commit('globals/setShowCollectionsModal', val)
      }
    },
    title() {
      if (this.showBatchCollectionModal) {
        return this.$getString('MessageItemsSelected', [this.selectedBookIds.length])
      }
      return this.selectedLibraryItem ? this.selectedLibraryItem.media.metadata.title : ''
    },
    collections() {
      return this.$store.state.libraries.collections || []
    },
    bookCoverAspectRatio() {
      return this.$store.getters['libraries/getBookCoverAspectRatio']
    },
    selectedLibraryItem() {
      return this.$store.state.selectedLibraryItem
    },
    selectedLibraryItemId() {
      return this.selectedLibraryItem ? this.selectedLibraryItem.id : null
    },
    sortedCollections() {
      return this.collections
        .map((c) => {
          var includesBook = false
          if (this.showBatchCollectionModal) {
            // Only show collection added if all books are in the collection
            var collectionBookIds = c.books.map((b) => b.id)
            includesBook = !this.selectedBookIds.find((id) => !collectionBookIds.includes(id))
          } else {
            includesBook = !!c.books.find((b) => b.id === this.selectedLibraryItemId)
          }

          return {
            isBookIncluded: includesBook,
            ...c
          }
        })
        .sort((a, b) => (a.isBookIncluded ? -1 : 1))
    },
    showBatchCollectionModal() {
      return this.$store.state.globals.showBatchCollectionModal
    },
    selectedBookIds() {
      return (this.$store.state.globals.selectedMediaItems || []).map((i) => i.id)
    },
    currentLibraryId() {
      return this.$store.state.libraries.currentLibraryId
    },
    canSubmit() {
      return !!this.newCollectionName && (!!this.selectedLibraryItemId || !!this.selectedBookIds.length || !!this.selectedInlineBookIds.length)
    }
  },
  methods: {
    goSelectBooks() {
      // Navigate to current library bookshelf
      this.$router.push(`/library/${this.currentLibraryId}/bookshelf`)
      this.show = false
    },
    loadCollections() {
      this.processing = true
      this.$axios
        .$get(`/api/libraries/${this.currentLibraryId}/collections`)
        .then((data) => {
          if (data.results) {
            this.$store.commit('libraries/setCollections', data.results || [])
          }
        })
        .catch((error) => {
          console.error('Failed to get collections', error)
          this.$toast.error(this.$strings.ToastFailedToLoadData)
        })
        .finally(() => {
          this.processing = false
        })
    },
    loadInlineItems() {
      this.inlinePickerLoading = true
      const limit = 100
      this.$axios
        .$get(`/api/libraries/${this.currentLibraryId}/items?sort=media.metadata.title&desc=0&limit=${limit}&page=0&minified=1`)
        .then((data) => {
          this.inlineItems = data?.results || []
        })
        .catch((error) => {
          console.error('Failed to load items for inline picker', error)
          this.inlineItems = []
        })
        .finally(() => {
          this.inlinePickerLoading = false
        })
    },
    removeFromCollection(collection) {
      if (!this.selectedLibraryItemId && !this.selectedBookIds.length) return
      this.processing = true

      if (this.showBatchCollectionModal) {
        // BATCH Remove books
        this.$axios
          .$post(`/api/collections/${collection.id}/batch/remove`, { books: this.selectedBookIds })
          .then((updatedCollection) => {
            console.log(`Books removed from collection`, updatedCollection)
            this.processing = false
          })
          .catch((error) => {
            console.error('Failed to remove books from collection', error)
            this.$toast.error(this.$strings.ToastRemoveFailed)
            this.processing = false
          })
      } else {
        // Remove single book
        this.$axios
          .$delete(`/api/collections/${collection.id}/book/${this.selectedLibraryItemId}`)
          .then((updatedCollection) => {
            console.log(`Book removed from collection`, updatedCollection)
            this.processing = false
          })
          .catch((error) => {
            console.error('Failed to remove book from collection', error)
            this.$toast.error(this.$strings.ToastRemoveFailed)
            this.processing = false
          })
      }
    },
    addToCollection(collection) {
      if (!this.selectedLibraryItemId && !this.selectedBookIds.length) return
      this.processing = true

      if (this.showBatchCollectionModal) {
        // BATCH Add books
        this.$axios
          .$post(`/api/collections/${collection.id}/batch/add`, { books: this.selectedBookIds })
          .then((updatedCollection) => {
            console.log(`Books added to collection`, updatedCollection)
            this.processing = false
          })
          .catch((error) => {
            console.error('Failed to add books to collection', error)
            this.$toast.error(this.$strings.ToastCollectionItemsAddFailed)
            this.processing = false
          })
      } else {
        if (!this.selectedLibraryItemId) return

        this.$axios
          .$post(`/api/collections/${collection.id}/book`, { id: this.selectedLibraryItemId })
          .then((updatedCollection) => {
            console.log(`Book added to collection`, updatedCollection)
            this.processing = false
          })
          .catch((error) => {
            console.error('Failed to add book to collection', error)
            this.$toast.error(this.$strings.ToastCollectionItemsAddFailed)
            this.processing = false
          })
      }
    },
    submitCreateCollection() {
      if (!this.newCollectionName) {
        return
      }
      // Enforce backend rule: at least one book must be selected
      if (!this.selectedLibraryItemId && !this.selectedBookIds.length && !this.selectedInlineBookIds.length) {
        this.$toast.error(this.$strings.ToastCollectionCreateFailed + ': ' + (this.$strings.MessageCollectionNoBooks || 'No books selected'))
        return
      }
      this.processing = true

      var books = []
      if (this.showBatchCollectionModal && this.selectedBookIds.length) {
        books = this.selectedBookIds
      } else if (this.selectedLibraryItemId) {
        books = [this.selectedLibraryItemId]
      } else if (this.selectedInlineBookIds.length) {
        books = this.selectedInlineBookIds
      }

      var newCollection = {
        books: books,
        libraryId: this.currentLibraryId,
        name: this.newCollectionName
      }

      this.$axios
        .$post('/api/collections', newCollection)
        .then((data) => {
          console.log('New Collection Created', data)
          this.processing = false
          this.newCollectionName = ''
        })
        .catch((error) => {
          console.error('Failed to create collection', error)
          var errMsg = error.response ? error.response.data || '' : ''
          this.$toast.error(this.$strings.ToastCollectionCreateFailed + ': ' + errMsg)
          this.processing = false
        })
    }
  },
  mounted() {}
}
</script>
