## Add Comments

1. To add comments we need to create another model in our database. Open the file `blog/models.py` and here we need to create the new model:
```py
class Comment(models.Model):
    #When you delete a post you delete all the comments related to this post
    post = models.ForeignKey(Post, related_name='comments', on_delete=models.CASCADE)
    name = models.CharField(max_length=255)
    email = models.EmailField()
    body = models.TextField()
    created_at = models.DateTimeField(auto_now_add = True)
```

2. Then we need to crate the create the updates (`py manage.py makemigrations`) to the DB and updated (`py manage.py migrate`)

3. Then we need to create a form to summit the comments, so go the templates folder and create a new file call `blog/forms.py`:
```py
    from django import forms
    from .models import Comment

    class CommentForm(forms.ModelForm):
        #Class Meta is use for Configuration
        class Meta:
            model = Comment
            fields = ('name', 'email', 'body')
```

4. Then we need to open the the `blog/views.py` file and import the form class and update the detail view with the form for the comments:
```py
    from .forms import CommentForm

    def detail(request, slug):
        post = get_object_or_404(Post, slug=slug)

        form = CommentForm()

        #Make available the form in the front end
        return render(request,'blog/detail.html'{'post':post, 'form':form})
```

5. Update the `detail.html` to handle the form comment. 
```html

{% extends 'core/base.html'%} {% block title %}{{post.title}}{% endblock %}
{% block content %}
<section class="hero">
  <div class="hero-body">
    <div class="container">
      <section class="hero">
        <div class="columns">
          <div class="column is-8 is-offset-2">
            <div class="content is medium">
                <h2 class="subtitle is-4">
                  {{post.created_at | date:'M-d-Y'}}
                </h2>
                <h1 class="title">{{ post.title }}</h1>
                <p><strong>{{ post.intro }} </strong></p>
                <p>{{post.body}}</p>

                <hr>

                <h2 class="subtitle is-4">Comments</h2>
                <!--
                * The form.as_p will generate the HTML that we need 
                * Add the secutiry token: {csrf_token}
                -->
                <form method="POST">
                    {% csrf_token %}
                    {{ form.as_p }}
                    <div class="field">
                        <div class="control">    
                            <button class="button is-success">Submit Comment</button>
                        </div>
                    </div>
                </form>
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</section>
<div class="is-divider"></div>
{% endblock %}
```

6. Finally we need to handle the backend to update the comments in the detail form. To this go back to `blog/views.py` 
and check if the form was submity 
```py
    from django.shortcuts import redirect
    from .forms import CommentForm

    def detail(request, slug):
        post = get_object_or_404(Post, slug=slug)

        #If a new form was commit
        if request.method == 'POST':

            #Create new instance and pass the new data
            form = CommentForm(request.POST)

            if form.is_valid():
                #To avoid issues with the Forein Key dont'send this
                comment = form.save(commit = False)
                comment.post = post

                # Save data in the DB
                comment.save()

                #Refresh the page and update one more comment
                return redirect('post_detail', slug=slug)
        else:
            form = CommentForm()

        #Make available the form in the front end
        return render(request,'blog/detail.html'{'post':post, 'form':form})
```

7 Finally return to the datil view to display all the comments:
```html
{% extends 'core/base.html'%} {% block title %}{{post.title}}{% endblock %}
{% block content %}
<section class="hero">
  <div class="hero-body">
    <div class="container">
      <section class="hero">
        <div class="columns">
          <div class="column is-8 is-offset-2">
            <div class="content is medium">
                <h2 class="subtitle is-4">
                  {{post.created_at | date:'M-d-Y'}}
                </h2>
                <h1 class="title">{{ post.title }}</h1>
                <p><strong>{{ post.intro }} </strong></p>
                <p>{{post.body}}</p>

                <hr>

                <h2 class="subtitle is-4">Comments</h2>
                <!--
                * The form.as_p will generate the HTML that we need 
                * Add the secutiry token: {csrf_token}
                -->
                <form method="post" class="mb-6">
                    {% csrf_token %}
                    {{ form.as_p }}
                    <div class="field">
                        <div class="control">    
                            <button class="button is-success">Submit Comment</button>
                        </div>
                    </div>
                </form>

                <!--This came from the models Comments, we add the related_name as comments-->
                {% for comment in post.comments.all %}
                    <article class="media box">
                        <div class="media-contne">
                            <strong>{{ comment.name }}</strong><small>{{ comment.created_at | timesince }} ago</small>
                            {{ comment.body }}
                        </div>
                    </article>
                {% endfor %}
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</section>
<div class="is-divider"></div>
{% endblock %}

```