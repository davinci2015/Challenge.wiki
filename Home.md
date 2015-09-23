`
package co.infinum.academy.boatit.adapters;

import android.content.Context;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.ArrayAdapter;
import android.widget.TextView;

import java.util.List;

import butterknife.Bind;
import butterknife.ButterKnife;
import co.infinum.academy.boatit.R;
import co.infinum.academy.boatit.models.Comment;
import co.infinum.academy.boatit.models.User;

/**
 * Created by igor on 7/27/15.
 */
public class CommentAdapter extends ArrayAdapter<Comment> {

    public CommentAdapter(Context context, List<Comment> commentList) {
        super(context, R.layout.list_item_comment, commentList);
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        ViewHolder holder;

        if(convertView == null) {
            convertView = LayoutInflater.from(getContext()).inflate(R.layout.list_item_comment, parent, false);
            holder = new ViewHolder(convertView);
        } else {
            holder = (ViewHolder) convertView.getTag();
        }

        Comment comment = getItem(position);
        User author = comment.getAuthor();

        holder.commentTitle.setText(author.getFirstName().toUpperCase() + " " + author.getLastName().toUpperCase());
        holder.commentContent.setText(comment.getContent());

        return convertView;
    }

    static class ViewHolder {

        @Bind(R.id.comment_title)
        TextView commentTitle;

        @Bind(R.id.comment_content)
        TextView commentContent;

        public ViewHolder(View view) {
            ButterKnife.bind(this, view);
            view.setTag(this);
        }
    }
}

`