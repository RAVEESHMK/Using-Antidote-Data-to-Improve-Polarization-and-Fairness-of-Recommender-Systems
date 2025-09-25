# Using-Antidote-Data-to-Improve-Polarization-and-Fairness-of-Recommender-Systems
Recommender systems have become an integral part of our daily lives, helping us discover
content to read, watch, and purchase. While these systems are highly beneficial, they
can also reinforce social issues such as bias, discrimination, and polarization. To address
these challenges, the authors propose an innovative solution called ”antidote data.” Rather
than modifying the existing data or the behavior of the system, antidote data involves
adding strategically crafted user ratings to guide the system toward more balanced and less
polarized recommendations. Using a combination of optimization techniques and practical
heuristics, the authors demonstrate that even a small amount of antidote data can lead
to substantial improvements in fairness without significantly sacrificing system accuracy.
Their experiments on the MovieLens 1M dataset validate the effectiveness of this approach

#Experimental Design
In this study, the authors aimed to evaluate the effectiveness of antidote data in improv-
ing fairness and reducing polarization in recommender systems. The core idea behind the
experimental design was to integrate antidote data—a set of artificial user ratings strate-
gically chosen to influence the recommendation system in a more balanced direction—into
an existing recommender system. To do so, the authors used matrix factorization, a widely
used collaborative filtering technique, as the underlying model for the recommender system.
Matrix Factorization and Recommender System Setup: Matrix factorization is a tech-
nique that decomposes a user-item rating matrix into two smaller matrices, representing
latent factors for both users and items. This decomposition allows the system to predict
missing values (i.e., unobserved ratings) based on patterns in the data. In the context of
the experimental design, the authors applied matrix factorization to predict user ratings for
movies based on historical preferences. The recommender system’s goal was to generate a
ranking of movies for users that maximized accuracy while also minimizing bias.
Integration of Antidote Data: The primary innovation in this study was the introduction
of antidote data into the model. The antidote data consists of a small number of additional
artificial users whose ratings were designed to reduce the polarization in the system’s pre-
dictions. These artificial users did not come from the real user base, but instead, their
ratings were carefully crafted to fill gaps in areas where polarization was most prominent.
The rationale behind this was that by inserting these strategically selected ratings into the
model, it would force the recommender system to produce less extreme and more equitable
recommendations, particularly for groups that had been historically underrepresented or
unfairly treated.
The antidote data was injected into high-RMSE (Root Mean Squared Error) groups.
High-RMSE groups are typically the user-item pairs where the system struggles the most
to provide accurate predictions. These groups tend to represent areas where polarization is
most likely, as the system may overfit to the existing data without accounting for fairness
considerations. By targeting these groups specifically, the authors aimed to improve both
the accuracy and fairness of the system.
