Viewsets: A viewset is a way to combine the logic for multiple related views into a single class. In
other words, one viewset can replace multiple views.


`from rest_framework import viewsets`

`class PostViewSet(viewsets.ModelViewSet):`


* We are using ModelViewSet which provides both a list view and a detail view for us.
